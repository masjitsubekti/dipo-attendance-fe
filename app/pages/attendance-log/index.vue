<template>
  <div class="w-full space-y-4 animate-fade-in">
    <LayoutBreadcrumb :items="breadcrumbs" />

    <!-- Main Table List Modal Filter -->
    <TableListModalFilter
      permissionTag="ATTENDANCE_LOG"
      title="Data Log Presensi"
      headerClass="bg-red-600 dark:bg-red-700 text-white"
      defaultSortBy="attendanceDate"
      :headers="headers"
      :tableData="tableData"
      :loading="isLoading"
      :filterSchema="filterSchema"
      :filterList="{
        listInstitution,
        listPosition,
        listDepartment,
        listAttendanceType,
        listStatus,
        listMode,
      }"
      :actions="actions"
      :actionToolbars="actionToolbars"
      :actionLoading="{ exportItem: isExporting }"
      @fetchData="loadAll"
      @detailItem="openMapsModal"
      @exportItem="exportItem"
    >
      <!-- Date Column (DD-MM-YYYY) -->
      <template v-slot:[`item.attendanceDate`]="{ value }">
        <span>
          {{ formatDateOnly(value) }}
        </span>
      </template>

      <!-- Checkin Time Column (HH:mm) -->
      <template v-slot:[`item.checkinTime`]="{ value }">
        <span
          class="font-mono text-xs font-semibold text-emerald-700 dark:text-emerald-400"
        >
          {{ formatTimeOnly(value) }}
        </span>
      </template>

      <!-- Checkout Time Column (HH:mm) -->
      <template v-slot:[`item.checkoutTime`]="{ value }">
        <span
          class="font-mono text-xs font-semibold text-blue-700 dark:text-blue-400"
        >
          {{ formatTimeOnly(value) }}
        </span>
      </template>

      <!-- Attendance Type Column -->
      <template v-slot:[`item.attendanceType`]="{ value }">
        <span>
          {{ parseAttendanceType(value) }}
        </span>
      </template>

      <!-- Late Minutes Column -->
      <template v-slot:[`item.lateMinutes`]="{ value }">
        <span
          v-if="value > 0"
          class="font-mono text-xs font-semibold text-rose-600 dark:text-rose-400"
          :title="`${value} menit`"
        >
          {{ formatMinutes(value) }}
        </span>
        <span v-else class="text-slate-400 font-mono text-xs">—</span>
      </template>

      <!-- Early Leave Minutes Column -->
      <template v-slot:[`item.earlyLeaveMinutes`]="{ value }">
        <span
          v-if="value > 0"
          class="font-mono text-xs font-semibold text-amber-600 dark:text-amber-400"
          :title="`${value} menit`"
        >
          {{ formatMinutes(value) }}
        </span>
        <span v-else class="text-slate-400 font-mono text-xs">—</span>
      </template>

      <!-- Overtime Minutes Column -->
      <template v-slot:[`item.overtimeMinutes`]="{ value }">
        <span
          v-if="value > 0"
          class="font-mono text-xs font-semibold text-emerald-600 dark:text-emerald-400"
          :title="`${value} menit`"
        >
          {{ formatMinutes(value) }}
        </span>
        <span v-else class="text-slate-400 font-mono text-xs">—</span>
      </template>

      <!-- Mode Column (Presensi Mandiri vs Dispensasi) -->
      <template v-slot:[`item.mode`]="{ value }">
        <UiBadge :variant="value === 'manual' ? 'warning' : 'info'" size="sm">
          {{ value === "manual" ? "Dispensasi" : "Presensi" }}
        </UiBadge>
      </template>

      <!-- Status Column -->
      <template v-slot:[`item.status`]="{ item }">
        <UiBadge
          :variant="getStatusBadgeVariant(item.status, item.checkoutTime)"
        >
          {{ parseStatus(item.status, item.checkoutTime) }}
        </UiBadge>
      </template>
    </TableListModalFilter>

    <!-- Maps Presensi Modal Component -->
    <AttendanceLogMapModal v-model="showMapsModal" :item="selectedItem" />
  </div>
</template>

<script setup lang="ts">
import { useAuthStore } from "~/stores/auth";
import attendanceLogService from "@/services/attendance-log.service";
import institutionService from "@/services/institution.service";
import positionService from "@/services/position.service";
import departmentService from "@/services/department.service";
import { useExcelExport } from "~/composables/useExcelExport";

definePageMeta({
  layout: "admin",
  permission: "ATTENDANCE_LOG.VIEW",
});

const pageTitle = "Data Log Presensi";

useHead({
  title: pageTitle,
});

const authStore = useAuthStore();
const route = useRoute();
const logSvc = attendanceLogService();
const institutionSvc = institutionService();
const positionSvc = positionService();
const deptSvc = departmentService();
const { formatDate } = useFormat();
const { isExporting, exportToExcel } = useExcelExport();

const isLoading = ref(false);
const itemPerPage = ref(10);

const listInstitution: any = ref([]);
const listPosition: any = ref([]);
const listDepartment: any = ref([]);

const listMode = ref([
  { id: "auto", name: "Presensi" },
  { id: "manual", name: "Dispensasi" },
]);

const listAttendanceType = ref([
  { id: "regular", name: "REGULAR" },
  { id: "teaching", name: "TEACHING" },
]);

const listStatus = ref([
  { id: "present", name: "Hadir" },
  { id: "late", name: "Terlambat" },
  // { id: "absent", name: "Alpa" },
  // { id: "leave", name: "Izin / Cuti" },
  // { id: "holiday", name: "Hari Libur" },
  // { id: "incomplete", name: "Belum Pulang" },
]);

const getTodayDateString = () => {
  const d = new Date();
  return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, "0")}-${String(d.getDate()).padStart(2, "0")}`;
};

const getFirstDayOfMonthString = () => {
  const d = new Date();
  return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, "0")}-01`;
};

const getLastDayOfMonthString = () => {
  const d = new Date();
  const lastDay = new Date(d.getFullYear(), d.getMonth() + 1, 0).getDate();
  return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, "0")}-${String(lastDay).padStart(2, "0")}`;
};

const tableData: any = ref({
  items: [],
  meta: {
    totalItems: 0,
  },
});

const breadcrumbs = computed(() => [
  { label: "Dashboard", to: "/" },
  { label: "Log Presensi" },
]);

const headers = computed(() => [
  { key: "attendanceDate", title: "Tanggal", sortable: true },
  { key: "personNip", title: "NIP", sortable: true },
  { key: "personName", title: "Nama", sortable: true },
  { key: "institutionName", title: "Institusi", sortable: true },
  { key: "checkinTime", title: "Masuk", sortable: true, align: "center" },
  { key: "checkoutTime", title: "Pulang", sortable: true, align: "center" },
  { key: "attendanceType", title: "Jenis Kehadiran", sortable: true },
  { key: "lateMinutes", title: "Terlambat", sortable: true, align: "center" },
  {
    key: "earlyLeaveMinutes",
    title: "Pulang Cepat",
    sortable: true,
    align: "center",
  },
  { key: "status", title: "Status", sortable: true, align: "center" },
  { key: "mode", title: "Mode", sortable: true, align: "center" },
  { key: "actions", title: "Aksi", align: "center", width: "6%" },
]);

const filterSchema = computed(() => {
  const schema: any[] = [
    {
      name: "startDate",
      modalLabel: "Tanggal Awal",
      type: "date" as const,
      placeholder: "Tanggal Awal",
      colModalMd: 6,
      showInModal: true,
      showAboveTable: true,
      clearable: false,
      default: getTodayDateString(),
    },
    {
      name: "endDate",
      modalLabel: "Tanggal Akhir",
      type: "date" as const,
      placeholder: "Tanggal Akhir",
      colModalMd: 6,
      showInModal: true,
      showAboveTable: true,
      clearable: false,
      default: getTodayDateString(),
    },
    { name: "", type: "text" as const, colMd: 4 },
    {
      name: "q",
      type: "search" as const,
      placeholder: "cari (Tekan Enter)",
      colMd: 4,
      showAboveTable: true,
    },
  ];

  if (authStore.showInstitutionField) {
    schema.push({
      name: "institutionId",
      modalLabel: "Institusi",
      type: "autocomplete" as const,
      items: "listInstitution",
      placeholder: "Pilih Institusi",
      valueKey: "id",
      textKey: "name",
      colModalMd: 6,
      showInModal: true,
    });
  }

  schema.push(
    {
      name: "departmentId",
      modalLabel: "Departemen",
      type: "autocomplete" as const,
      items: "listDepartment",
      placeholder: "Pilih Departemen",
      valueKey: "id",
      textKey: "name",
      colModalMd: 6,
      showInModal: true,
    },
    {
      name: "positionId",
      modalLabel: "Jabatan",
      type: "autocomplete" as const,
      items: "listPosition",
      placeholder: "Pilih Jabatan",
      valueKey: "id",
      textKey: "name",
      colModalMd: 6,
      showInModal: true,
    },
    {
      name: "attendanceType",
      modalLabel: "Jenis Kehadiran",
      type: "autocomplete" as const,
      items: "listAttendanceType",
      placeholder: "Pilih Kehadiran",
      valueKey: "id",
      textKey: "name",
      colModalMd: 6,
      showInModal: true,
    },
    {
      name: "mode",
      modalLabel: "Mode",
      type: "autocomplete" as const,
      items: "listMode",
      placeholder: "Pilih Mode",
      valueKey: "id",
      textKey: "name",
      colModalMd: 6,
      showInModal: true,
    },
    {
      name: "status",
      modalLabel: "Status",
      type: "autocomplete" as const,
      items: "listStatus",
      placeholder: "Pilih Status",
      valueKey: "id",
      textKey: "name",
      colModalMd: 6,
      showInModal: true,
    },
  );

  return schema;
});

const actions = computed(() => [
  {
    key: "detail",
    icon: "mdi-eye",
    color: "#0284c7",
    tooltip: "Detail Presensi",
    emit: "detailItem",
    permission: "VIEW",
  },
]);

const actionToolbars = computed(() => [
  {
    key: "exportItem",
    icon: "mdi-file-excel",
    color: "#ffffff",
    tooltip: "Export Excel",
    emit: "exportItem",
  },
]);

const formatDateOnly = (val: any) => {
  if (!val) return "—";
  return formatDate(val, "DD/MM/YYYY", true);
};

const formatTimeOnly = (val: any) => {
  if (!val) return "—";
  return formatDate(val, "HH:mm", true);
};

const formatMinutes = (val: number | null | undefined) => {
  if (!val || val <= 0) return "—";
  if (val >= 60) {
    const hours = Math.floor(val / 60);
    const mins = val % 60;
    return mins > 0 ? `${hours}j ${mins}m` : `${hours}j`;
  }
  return `${val}m`;
};

const parseAttendanceType = (typeStr: string | null) => {
  if (!typeStr) return "REGULAR";
  return typeStr.toUpperCase();
};

const parseStatus = (status: string | null, checkoutTime?: any) => {
  if (!status && checkoutTime) return "Hadir";
  if (!status) return "—";
  const s = status.toLowerCase();
  if (s === "present") return "Hadir";
  if (s === "late") return "Terlambat";
  if (s === "absent") return "Alpa";
  if (s === "leave") return "Izin / Cuti";
  if (s === "holiday") return "Hari Libur";
  if (s === "incomplete") return "Belum Pulang";
  return status;
};

const getStatusBadgeVariant = (
  status: string | null,
  checkoutTime?: any,
): "success" | "warning" | "danger" | "info" | "default" | "primary" => {
  if (!status && checkoutTime) return "success";
  if (!status) return "default";
  const s = status.toLowerCase();
  if (s === "present") return "success";
  if (s === "late") return "warning";
  if (s === "absent") return "danger";
  if (s === "leave") return "primary";
  if (s === "holiday") return "default";
  if (s === "incomplete") return "warning";
  return "default";
};

const loadOptions = async () => {
  try {
    if (authStore.showInstitutionField) {
      const instRes: any = await institutionSvc.retrieveAll();
      listInstitution.value = instRes.data || instRes || [];
    }

    const filterParams = authStore.userInstitutionId
      ? { institutionId: authStore.userInstitutionId }
      : {};

    const posRes: any = await positionSvc.retrieveAll(filterParams);
    listPosition.value = posRes.data || posRes || [];

    const deptRes: any = await deptSvc.retrieveAll(filterParams);
    listDepartment.value = deptRes.data || deptRes || [];
  } catch (err) {
    console.error("[AttendanceLog] Failed to load filter options:", err);
  }
};

async function loadAll() {
  const {
    pageNumber,
    pageSize,
    q,
    sortBy,
    sortType,
    institutionId,
    positionId,
    departmentId,
    attendanceType,
    status,
    mode,
    startDate,
    endDate,
  } = route.query;
  isLoading.value = true;

  const targetInstitutionId = authStore.userInstitutionId ?? institutionId;

  await logSvc
    .retrieve({
      q: q,
      pageSize: pageSize ? pageSize : itemPerPage.value,
      pageNumber: pageNumber ? pageNumber : 1,
      sortBy: sortBy,
      sortType: sortType,
      institutionId: targetInstitutionId,
      positionId: positionId,
      departmentId: departmentId,
      attendanceType: attendanceType,
      status: status,
      mode: mode,
      startDate: startDate ? startDate : getTodayDateString(),
      endDate: endDate ? endDate : getTodayDateString(),
    })
    .then((res: any) => {
      isLoading.value = false;
      tableData.value = {
        items: res.data != null ? res.data.items : [],
        meta: res.data?.meta || { totalItems: 0 },
      };
    })
    .catch(() => {
      isLoading.value = false;
    });
}

async function exportItem() {
  const {
    q,
    sortBy,
    sortType,
    institutionId,
    positionId,
    departmentId,
    attendanceType,
    status,
    mode,
    startDate,
    endDate,
  } = route.query;
  const targetInstitutionId = authStore.userInstitutionId ?? institutionId;

  const response: any = await logSvc.retrieve({
    q: q,
    pageSize: 1,
    pageNumber: 1,
    sortBy: sortBy,
    sortType: sortType,
    institutionId: targetInstitutionId,
    positionId: positionId,
    departmentId: departmentId,
    attendanceType: attendanceType,
    status: status,
    mode: mode,
    startDate: startDate ? startDate : getTodayDateString(),
    endDate: endDate ? endDate : getTodayDateString(),
    ignorePaging: true,
  });

  const items = response.data?.items || response.data || [];

  const data = items.map((item: any) => ({
    attendanceDate: formatDateOnly(item.attendanceDate),
    personNip: item.personNip || "-",
    personName: item.personName || "-",
    institutionName: item.institutionName || "-",
    checkinTime: formatTimeOnly(item.checkinTime),
    checkoutTime: formatTimeOnly(item.checkoutTime),
    attendanceType: parseAttendanceType(item.attendanceType),
    lateMinutes: formatMinutes(item.lateMinutes),
    earlyLeaveMinutes: formatMinutes(item.earlyLeaveMinutes),
    mode: item.mode === "manual" ? "Dispensasi" : "Presensi",
    status: parseStatus(item.status, item.checkoutTime),
  }));

  await exportToExcel({
    data,
    filename: pageTitle,
    sheetName: pageTitle,
    headerOptions: {
      subtitle: pageTitle,
    },
    columns: [
      { header: "Tanggal", key: "attendanceDate", width: 15 },
      { header: "NIP", key: "personNip", width: 20 },
      { header: "Nama", key: "personName", width: 30 },
      { header: "Institusi", key: "institutionName", width: 25 },
      { header: "Masuk", key: "checkinTime", width: 12 },
      { header: "Pulang", key: "checkoutTime", width: 12 },
      { header: "Jenis Kehadiran", key: "attendanceType", width: 20 },
      { header: "Terlambat", key: "lateMinutes", width: 15 },
      { header: "Pulang Cepat", key: "earlyLeaveMinutes", width: 15 },
      { header: "Mode", key: "mode", width: 15 },
      { header: "Status", key: "status", width: 15 },
    ],
  });
}

// Maps Presensi Modal Component Logic
const showMapsModal = ref(false);
const selectedItem = ref<any>(null);

const openMapsModal = (item: any) => {
  selectedItem.value = item;
  showMapsModal.value = true;
};

onMounted(() => {
  loadOptions();
});
</script>
