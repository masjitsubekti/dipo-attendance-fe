<template>
  <div class="w-full space-y-5 animate-fade-in pb-10">
    <!-- Top Breadcrumb & Actions -->
    <div class="flex flex-wrap items-center justify-between gap-3">
      <LayoutBreadcrumb :items="breadcrumbs" />

      <div class="flex items-center gap-2">
        <UiButton color="secondary" variant="outline" size="sm" @click="goBack">
          <i class="mdi mdi-arrow-left mr-1.5"></i>
          Kembali
        </UiButton>
        <UiButton
          v-if="person && canEditPerson"
          color="warning"
          size="sm"
          @click="goToEdit"
        >
          <i class="mdi mdi-pencil mr-1.5"></i>
          Ubah Data
        </UiButton>
      </div>
    </div>

    <!-- Loading State -->
    <UiCard v-if="isLoadingPerson" class="py-16">
      <div
        class="flex flex-col items-center justify-center gap-3 text-slate-500"
      >
        <UiSpinner class="w-9 h-9 text-primary-600" />
        <span class="text-sm">Memuat data pegawai...</span>
      </div>
    </UiCard>

    <!-- Not Found / Empty -->
    <UiCard v-else-if="!person" class="py-16 text-center">
      <div
        class="flex flex-col items-center justify-center gap-2 text-slate-500"
      >
        <div
          class="w-14 h-14 rounded-full bg-slate-100 dark:bg-slate-800 flex items-center justify-center mb-1"
        >
          <i class="mdi mdi-account-off-outline text-3xl text-slate-400"></i>
        </div>
        <p class="text-base font-semibold text-slate-700 dark:text-slate-200">
          Data pegawai tidak ditemukan
        </p>
        <p class="text-xs text-slate-400">
          Pastikan pegawai masih tersedia atau kembali ke daftar pegawai.
        </p>
      </div>
    </UiCard>

    <!-- Main 2-Column Profile + Tabs Layout -->
    <div v-else class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
      <!-- Left Profile Summary Card -->
      <div class="lg:col-span-4">
        <UiCard class="overflow-hidden !p-0">
          <!-- Subtle Top Banner -->
          <div
            class="h-24 bg-gradient-to-r from-primary-600 to-primary-500 relative"
          >
            <div class="absolute top-3 right-3">
              <UiBadge
                :variant="statusBadgeVariant(person.status)"
                class="shadow-xs capitalize"
              >
                {{ person.status || "aktif" }}
              </UiBadge>
            </div>
          </div>

          <div class="px-6 pb-6 -mt-12 text-center">
            <!-- Avatar / Photo -->
            <div
              class="relative inline-flex items-center justify-center w-24 h-24 rounded-full ring-4 ring-white dark:ring-slate-800 bg-primary-100 dark:bg-primary-900/50 text-primary-700 dark:text-primary-300 shadow-md overflow-hidden"
            >
              <img
                v-if="person.photo"
                :src="getFileUrl(person.photo)"
                :alt="person.name"
                class="w-full h-full object-cover"
              />
              <span v-else class="text-2xl font-bold tracking-wide">
                {{ getInitials(person.name) }}
              </span>
            </div>

            <h2
              class="mt-3 text-lg font-bold text-slate-900 dark:text-white leading-snug"
            >
              {{ person.name }}
            </h2>
            <p
              class="text-xs font-mono text-slate-500 dark:text-slate-400 mt-0.5"
            >
              NIP: {{ person.nip || "—" }}
            </p>
            <!-- <p
              v-if="person.positionName"
              class="text-xs font-medium text-primary-600 dark:text-primary-400 mt-1"
            >
              {{ person.positionName }}
            </p> -->

            <!-- Summary Highlight List -->
            <div
              class="mt-6 pt-5 border-t border-slate-100 dark:border-slate-700/80 space-y-3.5 text-left"
            >
              <div class="flex items-center gap-3">
                <div
                  class="w-9 h-9 rounded-lg bg-amber-50 dark:bg-amber-900/30 text-amber-600 dark:text-amber-400 flex items-center justify-center shrink-0"
                >
                  <i class="mdi mdi-office-building-outline text-lg"></i>
                </div>
                <div class="min-w-0 flex-1">
                  <p
                    class="text-[11px] uppercase tracking-wider font-medium text-slate-400 dark:text-slate-500"
                  >
                    Institusi / Sekolah
                  </p>
                  <p
                    class="text-sm font-semibold text-slate-800 dark:text-slate-100 truncate"
                  >
                    {{ person.institutionName || "—" }}
                  </p>
                </div>
              </div>

              <div class="flex items-center gap-3">
                <div
                  class="w-9 h-9 rounded-lg bg-emerald-50 dark:bg-emerald-900/30 text-emerald-600 dark:text-emerald-400 flex items-center justify-center shrink-0"
                >
                  <i class="mdi mdi-domain text-lg"></i>
                </div>
                <div class="min-w-0 flex-1">
                  <p
                    class="text-[11px] uppercase tracking-wider font-medium text-slate-400 dark:text-slate-500"
                  >
                    Departemen / Divisi
                  </p>
                  <p
                    class="text-sm font-semibold text-slate-800 dark:text-slate-100 truncate"
                  >
                    {{ person.departmentName || "—" }}
                  </p>
                </div>
              </div>

              <div class="flex items-center gap-3">
                <div
                  class="w-9 h-9 rounded-lg bg-cyan-50 dark:bg-cyan-900/30 text-cyan-600 dark:text-cyan-400 flex items-center justify-center shrink-0"
                >
                  <i class="mdi mdi-briefcase-outline text-lg"></i>
                </div>
                <div class="min-w-0 flex-1">
                  <p
                    class="text-[11px] uppercase tracking-wider font-medium text-slate-400 dark:text-slate-500"
                  >
                    Jabatan
                  </p>
                  <p
                    class="text-sm font-semibold text-slate-800 dark:text-slate-100 truncate"
                  >
                    {{ person.positionName || "—" }}
                  </p>
                </div>
              </div>

              <div class="flex items-center gap-3">
                <div
                  class="w-9 h-9 rounded-lg bg-blue-50 dark:bg-blue-900/30 text-blue-600 dark:text-blue-400 flex items-center justify-center shrink-0"
                >
                  <i class="mdi mdi-clock-outline text-lg"></i>
                </div>
                <div class="min-w-0 flex-1">
                  <p
                    class="text-[11px] uppercase tracking-wider font-medium text-slate-400 dark:text-slate-500"
                  >
                    Jam Kerja Terakhir
                  </p>
                  <p
                    v-if="latestShift"
                    class="text-sm font-semibold text-slate-800 dark:text-slate-100 truncate"
                  >
                    {{ latestShift.shiftName }}
                  </p>
                  <p
                    v-if="latestShift?.effectiveFrom"
                    class="text-[11px] text-slate-500 dark:text-slate-400"
                  >
                    Berlaku mulai
                    {{ formatDateOnly(latestShift.effectiveFrom) }}
                  </p>
                  <p
                    v-else-if="!latestShift"
                    class="text-sm italic text-slate-400"
                  >
                    Belum diatur
                  </p>
                </div>
              </div>
            </div>
          </div>
        </UiCard>
      </div>

      <!-- Right Detail Card with Tabs -->
      <div class="lg:col-span-8">
        <UiCard>
          <UiTabs v-model="activeTab" :tabs="tabs" variant="underline">
            <!-- Tab 1: Data Pegawai -->
            <template #data>
              <div class="space-y-6 pt-1">
                <!-- Section 1: Informasi Pribadi -->
                <div>
                  <div class="flex items-center gap-2 mb-4">
                    <div
                      class="w-7 h-7 rounded-md bg-primary-50 dark:bg-primary-900/30 text-primary-600 dark:text-primary-400 flex items-center justify-center"
                    >
                      <i class="mdi mdi-account-card text-base"></i>
                    </div>
                    <h3
                      class="text-sm font-bold text-slate-800 dark:text-slate-100"
                    >
                      Informasi Pribadi &amp; Kepegawaian
                    </h3>
                  </div>

                  <div
                    class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-x-6 gap-y-5"
                  >
                    <div>
                      <p
                        class="text-[11px] uppercase tracking-wider font-medium text-slate-400 dark:text-slate-500"
                      >
                        NIP / ID Pegawai
                      </p>
                      <p
                        class="mt-1 font-mono text-sm font-semibold text-slate-900 dark:text-white"
                      >
                        {{ person.nip || "—" }}
                      </p>
                    </div>

                    <div class="sm:col-span-2">
                      <p
                        class="text-[11px] uppercase tracking-wider font-medium text-slate-400 dark:text-slate-500"
                      >
                        Nama Lengkap
                      </p>
                      <p
                        class="mt-1 text-sm font-semibold text-slate-900 dark:text-white"
                      >
                        {{ person.name || "—" }}
                      </p>
                    </div>

                    <div>
                      <p
                        class="text-[11px] uppercase tracking-wider font-medium text-slate-400 dark:text-slate-500"
                      >
                        Jenis Kelamin
                      </p>
                      <p
                        class="mt-1 text-sm font-medium text-slate-800 dark:text-slate-200"
                      >
                        {{ formatGender(person.gender) }}
                      </p>
                    </div>

                    <div>
                      <p
                        class="text-[11px] uppercase tracking-wider font-medium text-slate-400 dark:text-slate-500"
                      >
                        Tanggal Lahir
                      </p>
                      <p
                        class="mt-1 text-sm font-medium text-slate-800 dark:text-slate-200"
                      >
                        {{ formatDateOnly(person.birthDate) }}
                      </p>
                    </div>

                    <div>
                      <p
                        class="text-[11px] uppercase tracking-wider font-medium text-slate-400 dark:text-slate-500"
                      >
                        TMT (Mulai Kerja)
                      </p>
                      <p
                        class="mt-1 text-sm font-medium text-slate-800 dark:text-slate-200"
                      >
                        {{ formatDateOnly(person.tmt) }}
                      </p>
                    </div>
                  </div>
                </div>

                <!-- Section 2: Kontak & Alamat -->
                <div
                  class="pt-5 border-t border-slate-100 dark:border-slate-700/80"
                >
                  <div class="flex items-center gap-2 mb-4">
                    <div
                      class="w-7 h-7 rounded-md bg-emerald-50 dark:bg-emerald-900/30 text-emerald-600 dark:text-emerald-400 flex items-center justify-center"
                    >
                      <i class="mdi mdi-contacts-outline text-base"></i>
                    </div>
                    <h3
                      class="text-sm font-bold text-slate-800 dark:text-slate-100"
                    >
                      Kontak &amp; Alamat
                    </h3>
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-x-6 gap-y-5">
                    <div class="flex items-start gap-3">
                      <i
                        class="mdi mdi-phone-outline text-lg text-slate-400 mt-0.5"
                      ></i>
                      <div class="min-w-0 flex-1">
                        <p
                          class="text-[11px] uppercase tracking-wider font-medium text-slate-400 dark:text-slate-500"
                        >
                          Nomor Telepon
                        </p>
                        <p
                          class="mt-0.5 text-sm font-medium text-slate-800 dark:text-slate-200"
                        >
                          {{ person.phone || "—" }}
                        </p>
                      </div>
                    </div>

                    <div class="flex items-start gap-3">
                      <i
                        class="mdi mdi-email-outline text-lg text-slate-400 mt-0.5"
                      ></i>
                      <div class="min-w-0 flex-1">
                        <p
                          class="text-[11px] uppercase tracking-wider font-medium text-slate-400 dark:text-slate-500"
                        >
                          Email
                        </p>
                        <p
                          class="mt-0.5 text-sm font-medium text-slate-800 dark:text-slate-200 break-all"
                        >
                          {{ person.email || "—" }}
                        </p>
                      </div>
                    </div>

                    <div class="sm:col-span-2 flex items-start gap-3">
                      <i
                        class="mdi mdi-map-marker-outline text-lg text-slate-400 mt-0.5"
                      ></i>
                      <div class="min-w-0 flex-1">
                        <p
                          class="text-[11px] uppercase tracking-wider font-medium text-slate-400 dark:text-slate-500"
                        >
                          Alamat Lengkap
                        </p>
                        <p
                          class="mt-0.5 text-sm font-medium text-slate-800 dark:text-slate-200 whitespace-pre-line"
                        >
                          {{ person.address || "—" }}
                        </p>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </template>

            <!-- Tab 2: History Jam Kerja -->
            <template #history>
              <div class="space-y-4 pt-1">
                <!-- <div class="flex flex-wrap items-center justify-between gap-2">
                  <p class="text-xs text-slate-500 dark:text-slate-400">
                    Riwayat penugasan jam kerja / shift untuk
                    <strong>{{ person.name }}</strong> (diurutkan dari yang
                    terbaru).
                  </p>
                  <UiButton
                    size="xs"
                    color="secondary"
                    variant="outline"
                    :loading="isLoadingHistory"
                    @click="loadShiftHistory"
                  >
                    <i class="mdi mdi-refresh mr-1"></i>
                    Muat Ulang
                  </UiButton>
                </div> -->

                <UiTable
                  :columns="historyHeaders"
                  :data="historyData.items"
                  :loading="isLoadingHistory"
                  item-key="id"
                  empty-message="Belum ada riwayat penugasan jam kerja"
                >
                  <template #cell-no="{ index }">
                    {{
                      (historyPaging.pageNumber - 1) * historyPaging.pageSize +
                      index +
                      1
                    }}
                  </template>

                  <template #cell-shiftCode="{ row }">
                    <span
                      class="font-mono text-xs font-semibold text-slate-700 dark:text-slate-300"
                    >
                      {{ row.shiftCode || "—" }}
                    </span>
                  </template>

                  <template #cell-shiftName="{ row }">
                    <span class="font-semibold text-slate-900 dark:text-white">
                      {{ row.shiftName || "—" }}
                    </span>
                  </template>

                  <template #cell-effectiveFrom="{ row }">
                    {{ formatDateOnly(row.effectiveFrom) }}
                  </template>

                  <template #cell-status="{ row }">
                    <UiBadge
                      :variant="
                        row.id === latestShift?.id ? 'success' : 'secondary'
                      "
                      size="sm"
                    >
                      {{
                        row.id === latestShift?.id
                          ? "Jam Kerja Terakhir"
                          : "Riwayat"
                      }}
                    </UiBadge>
                  </template>

                  <template #cell-createdAt="{ row }">
                    <span class="text-xs text-slate-500 dark:text-slate-400">
                      {{ formatDateTime(row.createdAt) }}
                    </span>
                  </template>
                </UiTable>

                <div
                  v-if="historyData.meta.totalItems > 0"
                  class="flex flex-wrap items-center justify-between gap-4 pt-1"
                >
                  <div
                    class="flex items-center gap-2 text-sm text-slate-800 dark:text-slate-200"
                  >
                    <span>{{ $t("Tampilkan") }}</span>
                    <select
                      v-model="historyPaging.pageSize"
                      @change="onHistoryPageSizeChange"
                      class="px-2 py-1 border border-slate-300 dark:border-slate-600 rounded-lg bg-white dark:bg-slate-800 text-slate-700 dark:text-slate-300 focus:outline-none focus:ring-2 focus:ring-primary-500/50"
                    >
                      <option :value="10">10</option>
                      <option :value="20">20</option>
                      <option :value="50">50</option>
                    </select>
                    <span
                      >{{ $t("Dari") }} {{ historyData.meta.totalItems }}
                      {{ $t("data") }}</span
                    >
                  </div>

                  <UiPagination
                    :current-page="historyPaging.pageNumber"
                    :total-items="historyData.meta.totalItems"
                    :items-per-page="historyPaging.pageSize"
                    @update:current-page="onHistoryPageChange"
                  />
                </div>
              </div>
            </template>
          </UiTabs>
        </UiCard>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import personService from "@/services/person.service";
import workShiftPatternService from "@/services/work-shift-pattern.service";
import { usePermission } from "~/composables/usePermission";
import { useFormat } from "~/composables/useFormat";
import { useFileUrl } from "~/composables/useFileUrl";

definePageMeta({
  layout: "admin",
  permission: "PERSON.VIEW",
});

const pageTitle = "Detail Pegawai";
useHead({
  title: pageTitle,
});

const route = useRoute();
const router = useRouter();
const personSvc = personService();
const patternSvc = workShiftPatternService();
const { canModifyItem, hasPermission } = usePermission();
const { formatDate } = useFormat();
const { getFileUrl } = useFileUrl();

const activeTab = ref("data");
const tabs = [
  { id: "data", name: "Data Pegawai", icon: "mdi-account-outline" },
  { id: "history", name: "History Jam Kerja", icon: "mdi-clock-outline" },
];

const isLoadingPerson = ref(false);
const isLoadingHistory = ref(false);
const person = ref<any>(null);
const latestShift = ref<any>(null);

const historyPaging = ref({
  pageNumber: 1,
  pageSize: 10,
});

const historyData = ref<{
  items: any[];
  meta: { totalItems: number };
}>({
  items: [],
  meta: { totalItems: 0 },
});

const historyHeaders = [
  { key: "no", label: "No", sortable: false, width: "6%" },
  { key: "shiftCode", label: "Kode Shift", sortable: false, width: "16%" },
  { key: "shiftName", label: "Shift / Jam Kerja", sortable: false },
  {
    key: "effectiveFrom",
    label: "Berlaku Mulai",
    sortable: false,
    width: "16%",
  },
  {
    key: "status",
    label: "Status",
    align: "center" as const,
    sortable: false,
    width: "16%",
  },
  { key: "createdAt", label: "Tanggal Input", sortable: false, width: "18%" },
];

const personId = computed(() => route.query.id);

const breadcrumbs = computed(() => [
  { label: "Dashboard", to: "/" },
  { label: "Master Data" },
  { label: "Pegawai", to: "/master/person" },
  { label: person.value?.name || "Detail" },
]);

const canEditPerson = computed(() => {
  return hasPermission("PERSON.UPDATE") && canModifyItem(person.value);
});

function getInitials(name: string | null | undefined) {
  if (!name) return "?";
  const parts = String(name).trim().split(/\s+/).filter(Boolean);
  if (parts.length === 1) return parts[0]!.slice(0, 2).toUpperCase();
  return `${parts[0]![0] || ""}${parts[1]![0] || ""}`.toUpperCase();
}

function statusBadgeVariant(
  status: string | null | undefined,
): "success" | "warning" | "danger" | "default" {
  const s = String(status || "").toLowerCase();
  if (s === "aktif" || s === "active") return "success";
  if (s === "cuti") return "warning";
  if (s === "nonaktif" || s === "pensiun") return "danger";
  return "default";
}

function formatGender(val: string | null | undefined) {
  if (val === "L") return "Laki-laki";
  if (val === "P") return "Perempuan";
  return val || "—";
}

function formatDateOnly(val: any) {
  if (!val) return "—";
  return formatDate(val, "DD/MM/YYYY", true);
}

function formatDateTime(val: any) {
  if (!val) return "—";
  return formatDate(val, "DD/MM/YYYY HH:mm");
}

function goBack() {
  router.push("/master/person");
}

function goToEdit() {
  if (!personId.value) return;
  router.push(`/master/person/form?id=${personId.value}`);
}

async function loadPerson() {
  if (!personId.value) return;
  isLoadingPerson.value = true;
  await personSvc
    .retrieveById(personId.value)
    .then((res: any) => {
      person.value = res.data || null;
    })
    .catch((err: any) => {
      console.error("Failed to load person detail", err);
      person.value = null;
    })
    .finally(() => {
      isLoadingPerson.value = false;
    });
}

async function loadLatestShift() {
  if (!personId.value) return;
  await patternSvc
    .retrieveLatest({
      personId: personId.value,
      pageNumber: 1,
      pageSize: 1,
    })
    .then((res: any) => {
      latestShift.value = res.data?.items?.[0] || null;
    })
    .catch(() => {
      latestShift.value = null;
    });
}

async function loadShiftHistory() {
  if (!personId.value) return;
  isLoadingHistory.value = true;
  await patternSvc
    .retrieve({
      personId: personId.value,
      pageNumber: historyPaging.value.pageNumber,
      pageSize: historyPaging.value.pageSize,
      sortBy: "effectiveFrom",
      sortType: "desc",
    })
    .then((res: any) => {
      historyData.value = {
        items: res.data?.items || [],
        meta: res.data?.meta || { totalItems: 0 },
      };
    })
    .catch((err: any) => {
      console.error("Failed to load shift history", err);
      historyData.value = {
        items: [],
        meta: { totalItems: 0 },
      };
    })
    .finally(() => {
      isLoadingHistory.value = false;
    });
}

function onHistoryPageChange(page: number) {
  historyPaging.value.pageNumber = page;
  loadShiftHistory();
}

function onHistoryPageSizeChange() {
  historyPaging.value.pageNumber = 1;
  loadShiftHistory();
}

watch(
  personId,
  (newId) => {
    if (!newId) return;
    historyPaging.value.pageNumber = 1;
    loadPerson();
    loadLatestShift();
    loadShiftHistory();
  },
  { immediate: true },
);
</script>
