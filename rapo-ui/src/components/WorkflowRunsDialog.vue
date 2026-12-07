<template>
  <q-dialog v-model="visible">
    <q-card class="column no-wrap" style="width: 1800px; max-width: 95vw; height: 88vh">
      <q-card-section class="row items-center q-py-sm">
        <div class="text-h6">Runs of {{ name || "every workflow" }}</div>
        <q-space />
        <q-toggle v-model="hideUnmet" dense label="Hide runs stopped by a condition" class="q-mr-md text-body2" />
        <q-btn aria-label="Refresh" flat round dense icon="fas fa-sync" @click="$refs.view.load()" />
        <q-btn aria-label="Close" flat round icon="fas fa-times" v-close-popup />
      </q-card-section>
      <q-separator />

      <workflow-runs-view ref="view" v-model:hide-unmet="hideUnmet" :name="name" :run-id="runId" :live="visible" class="col" style="min-height: 0" @changed="$emit('changed')" />
    </q-card>
  </q-dialog>
</template>

<script>
import WorkflowRunsView from "./WorkflowRunsView.vue";

// The runs of one workflow (or of all of them), with the steps and the logs of the one picked, in a dialog.
export default {
  components: { WorkflowRunsView },
  props: {
    modelValue: { type: Boolean, default: false },
    // The workflow, or null for the runs of every workflow.
    name: { type: String, default: null },
    // A run to show first.
    runId: { type: Number, default: null },
  },
  emits: ["update:modelValue", "changed"],
  data() {
    return { hideUnmet: false };
  },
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
