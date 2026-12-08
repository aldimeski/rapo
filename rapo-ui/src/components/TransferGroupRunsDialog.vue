<template>
  <q-dialog v-model="visible">
    <q-card class="column no-wrap" style="width: 1800px; max-width: 95vw; height: 88vh">
      <q-card-section class="row items-center q-py-sm">
        <div class="text-h6">Runs of group {{ name }}</div>
        <q-space />
        <q-btn aria-label="Refresh" flat round dense icon="fas fa-sync" @click="$refs.view.load()" />
        <q-btn aria-label="Close" flat round icon="fas fa-times" v-close-popup />
      </q-card-section>
      <q-separator />

      <transfer-group-runs-view ref="view" :name="name" :live="visible" class="col" style="min-height: 0" @changed="$emit('changed')" />
    </q-card>
  </q-dialog>
</template>

<script>
import TransferGroupRunsView from "./TransferGroupRunsView.vue";

// The runs of one group (or of every group), with the steps and the log of the one picked, in a dialog.
export default {
  components: { TransferGroupRunsView },
  props: {
    modelValue: { type: Boolean, default: false },
    name: { type: String, default: null },
  },
  emits: ["update:modelValue", "changed"],
  computed: {
    visible: {
      get() {
        return this.modelValue;
      },
      set(value) {
        this.$emit("update:modelValue", value);
      },
    },
  },
};
</script>
