<script setup>
import { ref } from "vue";
import { useI18n } from "vue-i18n";

import AppButton from "@/shared/components/AppButton.vue";
import AppInput from "@/shared/components/AppInput.vue";
import AppModal from "@/shared/components/AppModal.vue";
import AppTable from "@/shared/components/AppTable.vue";
import AppTextarea from "@/shared/components/AppTextarea.vue";
import EmptyState from "@/shared/components/EmptyState.vue";
import LoadingSpinner from "@/shared/components/LoadingSpinner.vue";
import LanguageToggle from "@/shared/components/LanguageToggle.vue";
import ThemeToggle from "@/shared/components/ThemeToggle.vue";

const { t } = useI18n();

const isModalOpen = ref(false);
const destination = ref("Siem Reap");
const notes = ref("");

const columns = [
  { key: "property", label: "Property" },
  { key: "location", label: "Location" },
  { key: "status", label: "Status" },
  { key: "price", label: "Price" },
];

const rows = [
  {
    id: 1,
    property: "Angkor Garden Hotel",
    location: "Siem Reap",
    status: "Approved",
    price: "$48/night",
  },
  {
    id: 2,
    property: "Riverside Boutique Stay",
    location: "Phnom Penh",
    status: "Pending",
    price: "$62/night",
  },
  {
    id: 3,
    property: "Coastal Family Resort",
    location: "Kampot",
    status: "Paid",
    price: "$55/night",
  },
];

const statusClass = (status) => {
  const normalizedStatus = status.toLowerCase();

  if (normalizedStatus === "approved") return "status-approved";
  if (normalizedStatus === "paid") return "status-paid";

  return "status-pending";
};
</script>

<template>
  <main class="mx-auto grid w-[min(1120px,calc(100%-32px))] gap-6 py-10">
    <section
      class="rounded-(--radius-panel) border border-(--color-border) bg-(--color-surface) p-8 shadow-(--shadow-panel)"
    >
      <div class="mb-4 flex flex-wrap items-start justify-between gap-4">
        <div>
          <p class="eyebrow">{{ t("componentsDemo.eyebrow") }}</p>
          <h1 class="text-(--color-text)">{{ t("componentsDemo.title") }}</h1>
        </div>
        <div class="flex flex-wrap justify-end gap-2">
          <ThemeToggle />
          <LanguageToggle />
        </div>
      </div>
      <p class="muted max-w-2xl">
        {{ t("componentsDemo.intro") }}
      </p>
    </section>

    <section class="grid gap-6 lg:grid-cols-2">
      <article
        class="rounded-lg border border-(--color-border) bg-(--color-surface) p-6 shadow-(--shadow-card)"
      >
        <p class="eyebrow">{{ t("componentsDemo.buttons") }}</p>
        <div class="mt-4 flex flex-wrap gap-3">
          <AppButton size="sm">{{ t("componentsDemo.small") }}</AppButton>
          <AppButton>{{ t("componentsDemo.primary") }}</AppButton>
          <AppButton size="lg">{{ t("componentsDemo.large") }}</AppButton>
          <AppButton variant="secondary">{{ t("componentsDemo.secondary") }}</AppButton>
          <AppButton variant="ghost">{{ t("componentsDemo.ghost") }}</AppButton>
          <AppButton variant="danger">{{ t("componentsDemo.danger") }}</AppButton>
          <AppButton loading>{{ t("componentsDemo.saving") }}</AppButton>
        </div>
      </article>

      <article
        class="rounded-lg border border-(--color-border) bg-(--color-surface) p-6 shadow-(--shadow-card)"
      >
        <p class="eyebrow">{{ t("componentsDemo.inputs") }}</p>
        <div class="mt-4 grid gap-4">
          <AppInput
            id="destination"
            v-model="destination"
            :label="t('componentsDemo.destination')"
            :placeholder="t('componentsDemo.enterDestination')"
          />
          <AppInput
            id="invalid-date"
            :label="t('componentsDemo.checkInDate')"
            type="date"
            :error="t('componentsDemo.invalidDate')"
          />
          <AppTextarea
            id="notes"
            v-model="notes"
            :label="t('componentsDemo.notes')"
            :placeholder="t('componentsDemo.addNotes')"
          />
        </div>
      </article>
    </section>

    <section
      class="rounded-lg border border-(--color-border) bg-(--color-surface) p-6 shadow-(--shadow-card)"
    >
      <div class="mb-4 flex flex-wrap items-center justify-between gap-3">
        <div>
          <p class="eyebrow">{{ t("componentsDemo.table") }}</p>
          <h2 class="m-0 text-2xl font-semibold text-(--color-text)">{{ t("componentsDemo.propertyOverview") }}</h2>
        </div>
        <AppButton variant="secondary" @click="isModalOpen = true">{{ t("componentsDemo.openModal") }}</AppButton>
      </div>

      <AppTable :columns="columns" :rows="rows">
        <template #cell-status="{ value }">
          <span class="status-badge" :class="statusClass(value)">{{ value }}</span>
        </template>
        <template #cell-price="{ value }">
          <strong class="text-(--color-primary)">{{ value }}</strong>
        </template>
      </AppTable>
    </section>

    <section class="grid gap-6 lg:grid-cols-2">
      <EmptyState
        :title="t('componentsDemo.noReservations')"
        :message="t('componentsDemo.noReservationsDesc')"
      >
        <template #action>
          <AppButton variant="secondary">{{ t("componentsDemo.refresh") }}</AppButton>
        </template>
      </EmptyState>

      <article
        class="grid place-items-center rounded-lg border border-(--color-border) bg-(--color-surface) p-8 shadow-(--shadow-card)"
      >
        <LoadingSpinner :label="t('componentsDemo.loadingRooms')" />
      </article>
    </section>

    <AppModal :open="isModalOpen" :title="t('componentsDemo.confirmPattern')" @close="isModalOpen = false">
      <p class="m-0 text-(--color-muted)">
        {{ t("componentsDemo.modalDesc") }}
      </p>
      <template #footer>
        <AppButton variant="ghost" @click="isModalOpen = false">{{ t("common.cancel") }}</AppButton>
        <AppButton @click="isModalOpen = false">{{ t("common.confirm") }}</AppButton>
      </template>
    </AppModal>
  </main>
</template>
