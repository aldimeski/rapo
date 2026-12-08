<template>
  <q-page>
    <div v-if="!ready">
      <h2 class="row items-center q-mb-lg">
        <q-skeleton type="QChip" width="90px" height="50px" class="q-mr-md" />
        <q-skeleton type="text" width="300px" height="60px" />
      </h2>
      <load-error-notice v-if="loadError" :message="`The group could not be loaded: ${loadError}`" @retry="reloadAfterError" />
      <editor-skeleton v-else :rows="2" />
    </div>
    <div v-else>
      <h2 class="row items-center q-gutter-x-lg q-mb-lg">
        <div>{{ !editorWritable ? "Group of transfers" : isNew ? "New group of transfers" : "Edit group of transfers" }}</div>
        <div class="row items-center no-wrap text-grey-7 page-subject">
          <q-chip size="lg">
            <q-avatar icon="fas fa-layer-group" color="indigo-5" text-color="white" class="type-avatar" />
            {{ form.name || "New group" }}
          </q-chip>
          <span class="q-ml-xs">{{ form.members.length }} transfer{{ form.members.length === 1 ? "" : "s" }}</span>
        </div>
      </h2>

      <q-card>
        <q-tabs v-model="tab" class="text-white bg-blue-grey-7" active-color="light-blue-1" indicator-color="light-blue-1" align="left" inline-label narrow-indicator no-caps>
          <q-tab name="general" label="General" icon="fas fa-window-maximize" />
          <q-tab name="transfers" :label="`Transfers (${form.members.length})`" icon="fas fa-list-ol" />
          <q-tab name="schedule" label="Schedule" :icon="form.scheduleOn ? 'fas fa-clock' : 'fas fa-circle-notch'" />
          <q-tab v-if="!isNew" name="runs" label="Run history" icon="fas fa-list-alt" />
        </q-tabs>

        <q-separator />

        <q-banner v-if="!editorWritable" dense class="bg-blue-grey-1 text-blue-grey-10">
          <template #avatar><q-icon name="fas fa-eye" size="16px" /></template>
          Read only: your token can view the groups but not change them.
        </q-banner>
        <q-banner v-if="problem" dense class="bg-red-1 text-red-10">
          <template #avatar><q-icon name="fas fa-exclamation-circle" size="16px" color="red" /></template>
          {{ problem }}
          <template #action><q-btn flat dense no-caps label="Dismiss" @click="problem = null" /></template>
        </q-banner>

        <q-form v-readonly-guard @submit="editorWritable && persist('stay')" @reset="cancel" :class="{ 'editor-readonly': !editorWritable }">
          <q-tab-panels v-model="tab" animated keep-alive>
            <!-- General -->
            <q-tab-panel name="general">
              <div class="q-ma-lg q-gutter-y-md panel-width">
                <q-input
                  v-model="form.name"
                  outlined
                  label="Name"
                  maxlength="128"
                  :readonly="!isNew"
                  :hint="isNew ? 'Letters, digits, dots, hyphens and underscores' : 'The name of a group is not changed'" />
                <q-input v-model="form.description" outlined label="Description" maxlength="500" />
                <div>
                  <q-toggle v-model="form.status" true-value="Y" false-value="N" label="On" />
                  <div class="text-caption text-grey-7">An off group is not started by its schedule; it can still be run by hand.</div>
                </div>
                <div class="row q-col-gutter-md">
                  <div class="col-6">
                    <q-select v-model="form.overlap" outlined emit-value map-options :options="overlaps" label="When it is started while it still runs" />
                    <div class="text-grey-7 text-caption q-mt-xs">{{ overlapCaption }}</div>
                  </div>
                  <div class="col-6">
                    <q-input v-model="form.notify_email" outlined label="E-mail on failure" maxlength="500" hint="Empty: the default address of rapo.ini ([JOBS] default_email). One mail for the whole group." />
                  </div>
                </div>
              </div>
            </q-tab-panel>

            <!-- Transfers -->
            <q-tab-panel name="transfers">
              <div class="q-ma-lg q-gutter-y-md panel-width">
                <div class="text-caption text-grey-7">
                  The group starts them one after another: the next one starts when the one before has ended. A transfer that fails stops the group. A transfer is in a group once, and may be in
                  other groups too. A click on a name opens the transfer.
                </div>
                <div v-if="!form.members.length" class="text-deep-orange-9"><q-icon name="fas fa-exclamation-circle" class="q-mr-xs" />No transfers yet: add one below.</div>
                <q-list v-else bordered separator class="rounded-borders">
                  <q-item v-for="(member, index) in form.members" :key="member" :class="{ 'bg-red-1': !known(member) }">
                    <q-item-section avatar>
                      <q-avatar size="26px" color="blue-grey-6" text-color="white" class="step-number">{{ index + 1 }}</q-avatar>
                    </q-item-section>
                    <q-item-section>
                      <q-item-label>
                        <router-link v-if="known(member)" :to="{ name: 'edit-transfer', params: { name: member } }" class="member-link text-weight-bold text-blue-grey-9">{{ member }}</router-link>
                        <span v-else class="text-weight-bold">{{ member }}</span>
                        <q-chip v-if="!known(member)" dense size="sm" color="deep-orange" text-color="white" class="q-ml-sm">No such transfer</q-chip>
                      </q-item-label>
                      <q-item-label v-if="describeMember(member)" caption>{{ describeMember(member) }}</q-item-label>
                    </q-item-section>
                    <q-item-section v-if="editorWritable" side>
                      <div class="row no-wrap items-center">
                        <q-btn aria-label="Move up" flat round dense size="sm" icon="fas fa-arrow-up" :disable="index === 0" @click="move(index, -1)" />
                        <q-btn aria-label="Move down" flat round dense size="sm" icon="fas fa-arrow-down" :disable="index === form.members.length - 1" @click="move(index, 1)" />
                        <q-btn aria-label="Take out" flat round dense size="sm" icon="fas fa-minus" color="primary" @click="form.members.splice(index, 1)" />
                      </div>
                    </q-item-section>
                  </q-item>
                </q-list>

                <q-select
                  v-if="editorWritable"
                  v-model="toAdd"
                  outlined
                  dense
                  use-input
                  input-debounce="0"
                  :options="options"
                  label="Add a transfer"
                  hint="The transfer is added at the end; the arrows move it"
                  class="add-select"
                  behavior="menu"
                  @filter="filterOptions"
                  @update:model-value="add">
                  <template v-slot:no-option>
                    <q-item><q-item-section class="text-grey">{{ transfers.length ? "Every transfer is in the group already, or none matches" : "There are no transfers yet" }}</q-item-section></q-item>
                  </template>
                </q-select>
              </div>
            </q-tab-panel>

            <!-- Schedule -->
            <q-tab-panel name="schedule">
              <div class="q-ma-lg q-gutter-y-md">
                <q-toggle v-model="form.scheduleOn" label="Scheduled in rapo" />
                <div class="text-caption text-grey-7">The scheduler of the transfers starts the group at these times. The transfers in it keep their own schedules. Without a schedule the group is run by hand.</div>
                <template v-if="form.scheduleOn">
                  <schedule-edit-box ref="box" v-model="form.schedule" :cascade="false" />
                  <div class="text-grey-8"><q-icon name="fas fa-clock" color="teal" class="q-mr-xs" />{{ scheduleText }}</div>
                </template>
              </div>
            </q-tab-panel>

            <!-- Run history: open to a token that can only view, like the rest of the page outside the form. -->
            <q-tab-panel v-if="!isNew" name="runs" class="editor-panel-open q-pa-none">
              <transfer-group-runs-view :name="form.name" :live="tab === 'runs'" toolbar class="runs-panel" />
            </q-tab-panel>
          </q-tab-panels>

          <div class="editor-actions row items-center q-gutter-sm q-px-lg q-py-sm">
            <template v-if="editorWritable">
              <q-btn label="Save" color="primary" :loading="saving" @click="persist('close')">
                <q-tooltip anchor="top left" self="bottom left" :offset="[0, 5]">Save and return to the groups</q-tooltip>
              </q-btn>
              <q-btn label="Apply" color="primary" outline :disable="!dirty || saving" @click="persist('stay')">
                <q-tooltip anchor="top left" self="bottom left" :offset="[0, 5]">Save and keep editing (Ctrl+S)</q-tooltip>
              </q-btn>
            </template>
            <q-btn :label="editorWritable ? 'Cancel' : 'Close'" type="reset" color="primary" flat />
            <q-space />
            <div v-if="dirty" class="text-orange-9 text-weight-medium row items-center no-wrap">
              <q-icon name="fas fa-circle" size="8px" class="q-mr-sm" />
              Unsaved changes
            </div>
          </div>
        </q-form>
      </q-card>
    </div>
  </q-page>
</template>

<script>
import EditorSkeleton from "./EditorSkeleton.vue";
import LoadErrorNotice from "./LoadErrorNotice.vue";
import ScheduleEditBox from "./ScheduleEditBox.vue";
import TransferGroupRunsView from "./TransferGroupRunsView.vue";
import { api, notifyError } from "../api";
import editorGuard from "../mixins/editorGuard";
import { toDateTimeString } from "../utils/format";
import { scheduleToUnits } from "../utils/job";
import { defaultSchedule, describeSchedule, parseSchedule, scheduleUnits } from "../utils/schedule";

const NAME_PATTERN = /^[A-Za-z0-9][A-Za-z0-9._-]{0,127}$/;
const OVERLAPS = [
  { label: "Skip: do not start it", value: "skip", caption: "A start while the group runs is refused (by hand) or recorded as canceled (by schedule)." },
  { label: "Queue: wait for the run before", value: "queue", caption: "The new run waits until the run before has ended, then runs." },
  { label: "Allow: run them together", value: "allow", caption: "Both runs go at once; a transfer that both have still waits for its own run to end." },
];

function emptyForm() {
  return { name: "", description: "", notify_email: "", status: "Y", overlap: "skip", members: [], scheduleOn: false, schedule: defaultSchedule() };
}

// The list the editor goes back to: the Groups tab of the transfers on the Jobs page, or the Transfers page for a token
// that may not open Jobs.
function listRoute(can) {
  return can("jobs", "view") ? { name: "jobs", query: { tab: "transfers", sub: "groups" } } : { name: "transfers", query: { sub: "groups" } };
}

// The editor of one group of transfers: General (name, description, on/off, overlap, mail), its transfers in the order
// they are run, its schedule and its runs. Like the other editors it asks before leaving unsaved changes, and Ctrl+S
// applies.
export default {
  mixins: [editorGuard],
  components: { EditorSkeleton, LoadErrorNotice, ScheduleEditBox, TransferGroupRunsView },
  props: ["name"],
  data() {
    return {
      ready: false,
      loadError: null,
      tab: ["general", "transfers", "schedule", "runs"].includes(this.$route.query.tab) ? this.$route.query.tab : "general",
      form: emptyForm(),
      savedJson: "",
      // The transfers there are ({name: row of get-transfers}), to pick from and to tell of one that is gone.
      transferRows: {},
      // The members as the server describes them (when each starts by itself and in the group).
      memberInfo: {},
      toAdd: null,
      options: [],
      saving: false,
      problem: null,
      overlaps: OVERLAPS,
    };
  },
  computed: {
    // For mixins/editorGuard.
    editorWritable() {
      return this.$can("datasources", "edit");
    },
    editorNoun() {
      return "Group";
    },
    isNew() {
      return this.name === "new";
    },
    dirty() {
      return this.ready && JSON.stringify(this.form) !== this.savedJson;
    },
    transfers() {
      return Object.keys(this.transferRows).sort();
    },
    overlapCaption() {
      return (OVERLAPS.find((item) => item.value === this.form.overlap) || {}).caption || "";
    },
    scheduleText() {
      try {
        return describeSchedule(JSON.stringify(scheduleToUnits(this.form.schedule)));
      } catch (error) {
        return "";
      }
    },
  },
  methods: {
    toDateTimeString,
    known(name) {
      return Boolean(this.transferRows[name]);
    },
    // Where the transfer is kept and when it starts by itself, as the list of the groups says.
    describeMember(name) {
      const row = this.transferRows[name];
      if (!row) {
        return "";
      }
      const parts = [row.source === "db" ? "Database" : "File"];
      if (row.description) {
        parts.push(row.description);
      }
      const info = this.memberInfo[name];
      if (info && info.own_next_fire) {
        parts.push(`by itself ${toDateTimeString(info.own_next_fire)}`);
      }
      return parts.join(" · ");
    },
    async initialLoad() {
      try {
        const table = await api("get-transfers", { loadingBar: false });
        this.transferRows = Object.fromEntries(table.params.filter((row) => row.source === "file" || row.source === "db").map((row) => [row.param_name, row]));
        if (this.isNew) {
          this.form = emptyForm();
          this.savedJson = JSON.stringify(this.form);
          this.ready = true;
          return;
        }
        this.loadGroup(await api("get-transfer-group", { params: { name: this.name } }));
        this.ready = true;
      } catch (error) {
        if (error.status === 404 && !this.isNew) {
          this.$q.notify({ type: "negative", message: `There is no group ${this.name}.` });
          this.$router.push(listRoute(this.$can));
          return;
        }
        this.loadError = error.message;
        notifyError("Failed to load the group.", error);
      }
    },
    reloadAfterError() {
      this.loadError = null;
      return this.initialLoad();
    },
    loadGroup(group) {
      const config = group.schedule_config;
      this.form = {
        name: group.group_name,
        description: group.description || "",
        notify_email: group.notify_email || "",
        status: group.status,
        overlap: group.overlap,
        members: group.members.map((member) => member.param_name),
        // A stored schedule the editor can not read starts over from the default.
        scheduleOn: Boolean(config) && Boolean(scheduleUnits(config)),
        schedule: config && scheduleUnits(config) ? parseSchedule(config) : defaultSchedule(),
      };
      this.memberInfo = Object.fromEntries(group.members.map((member) => [member.param_name, member]));
      this.problem = null;
      this.savedJson = JSON.stringify(this.form);
    },
    // The transfers that are not in the group yet, matching what is typed.
    filterOptions(text, update) {
      update(() => {
        const needle = (text || "").toLowerCase();
        this.options = this.transfers.filter((name) => !this.form.members.includes(name) && (!needle || name.toLowerCase().includes(needle)));
      });
    },
    add(name) {
      if (name && !this.form.members.includes(name)) {
        this.form.members.push(name);
      }
      this.$nextTick(() => (this.toAdd = null));
    },
    move(index, step) {
      const to = index + step;
      if (to < 0 || to >= this.form.members.length) {
        return;
      }
      const members = this.form.members.slice();
      [members[index], members[to]] = [members[to], members[index]];
      this.form.members = members;
    },
    // What can be seen without the server; a complaint switches to the tab it is about.
    validate() {
      const complain = (text, tab) => {
        this.$q.notify({ type: "negative", message: text });
        this.tab = tab;
        return false;
      };
      if (this.isNew && !NAME_PATTERN.test(this.form.name.trim())) {
        return complain("A group name has 1-128 letters, digits, dots, hyphens or underscores, and starts with a letter or a digit.", "general");
      }
      if (!this.form.members.length) {
        return complain("A group has at least one transfer.", "transfers");
      }
      const unknown = this.form.members.filter((member) => !this.known(member));
      if (unknown.length) {
        return complain(`There is no transfer ${unknown.join(", ")}: take it out.`, "transfers");
      }
      if (this.form.scheduleOn && this.$refs.box) {
        const problem = this.$refs.box.problem();
        if (problem) {
          return complain(problem, "schedule");
        }
      }
      return true;
    },
    // Save ("close": back to the list) or Apply ("stay").
    async persist(mode) {
      if (this.saving || !this.editorWritable) {
        return;
      }
      if (!this.isNew && !this.dirty) {
        this.$q.notify({ color: "grey-7", message: "No changes" });
        if (mode === "close") {
          this.$router.push(listRoute(this.$can));
        }
        return;
      }
      if (!this.validate()) {
        return;
      }
      await this.submit(mode);
    },
    async saveBeforeLeave() {
      if (!this.validate()) {
        return false;
      }
      return this.submit("leave");
    },
    // The write; true when saved. "leave": saved on leaving, the route guard goes on to where it was going.
    async submit(mode) {
      this.saving = true;
      this.problem = null;
      const name = this.form.name.trim();
      try {
        await api("save-transfer-group", {
          method: "POST",
          body: {
            name,
            members: this.form.members,
            description: this.form.description,
            notify_email: this.form.notify_email,
            status: this.form.status,
            overlap: this.form.overlap,
            schedule: this.form.scheduleOn ? scheduleToUnits(this.form.schedule) : null,
            create: this.isNew,
          },
        });
      } catch (error) {
        this.saving = false;
        this.problem = error.message;
        notifyError("The group was not saved.", error);
        return false;
      }
      this.saving = false;
      if (mode === "close" || mode === "leave") {
        this.savedJson = JSON.stringify(this.form);
        this.$q.notify({ type: "positive", message: `Group ${name} was saved successfully.` });
        if (mode === "close") {
          this.$router.push(listRoute(this.$can));
        }
        return true;
      }
      const wasNew = this.isNew;
      this.$q.notify({ type: "positive", message: `Group ${name} was saved.` });
      this.savedJson = JSON.stringify(this.form);
      if (wasNew) {
        await this.$router.replace({ name: "edit-transfer-group", params: { name } });
      }
      await this.reloadSaved(name);
      return true;
    },
    // The group as last saved (a conflict's Reload, and after Apply).
    async reloadSaved(name = this.form.name.trim()) {
      this.loadGroup(await api("get-transfer-group", { params: { name } }));
    },
    cancel() {
      // The route guard asks first when there are unsaved changes.
      this.$router.push(listRoute(this.$can));
    },
  },
  mounted() {
    return this.initialLoad();
  },
  // Leaving with unsaved changes (Cancel, the side menu, back) asks first: save, discard or keep editing.
  beforeRouteUpdate(to, from, next) {
    this.confirmLeave(next);
  },
  beforeRouteLeave(to, from, next) {
    this.confirmLeave(next);
  },
};
</script>

<style scoped>
/* A chip rounds its avatar with a fixed radius, which is not a circle at size xl. */
.q-chip .type-avatar {
  border-radius: 50%;
}
.panel-width {
  max-width: 1000px;
}
.add-select {
  max-width: 520px;
}
.step-number {
  font-size: 13px;
}
.member-link {
  text-decoration: none;
}
.member-link:hover {
  text-decoration: underline;
}
/* The runs fill the height left below the tabs, with a floor for a short window. */
.runs-panel {
  height: calc(100vh - 360px);
  min-height: 420px;
}
</style>
