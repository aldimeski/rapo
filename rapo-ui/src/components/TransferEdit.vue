<template>
  <q-page>
    <div v-if="!ready">
      <h2 class="row items-center q-mb-lg">
        <q-skeleton type="QChip" width="90px" height="50px" class="q-mr-md" />
        <q-skeleton type="text" width="300px" height="60px" />
      </h2>
      <load-error-notice v-if="loadError" :message="`The transfer could not be loaded: ${loadError}`" @retry="reloadAfterError" />
      <editor-skeleton v-else :rows="2" />
    </div>
    <div v-else>
      <h2 class="row items-center q-gutter-x-lg q-mb-lg">
        <div>{{ !editorWritable ? "Transfer" : isNew ? "New transfer" : "Edit transfer" }}</div>
        <div class="row items-center no-wrap text-grey-7 page-subject">
          <q-chip size="lg">
            <q-avatar :icon="form.where === 'db' ? 'fas fa-database' : 'fas fa-file-alt'" color="teal" text-color="white" class="type-avatar" />
            {{ form.name || "New transfer" }}
          </q-chip>
          <span class="q-ml-xs">{{ form.where === "db" ? "Database" : "File in param_dir" }}</span>
        </div>
      </h2>

      <q-card>
        <q-tabs v-model="tab" class="text-white bg-blue-grey-7" active-color="light-blue-1" indicator-color="light-blue-1" align="left" inline-label narrow-indicator no-caps outside-arrows mobile-arrows>
          <q-tab name="general" label="General" icon="fas fa-window-maximize" />
          <q-tab v-for="group in groups" :key="group" :name="group" :label="groupCount(group) ? `${group} (${groupCount(group)})` : group" class="group-tab" />
          <q-tab name="text" label="Text" icon="fas fa-align-left" />
          <q-tab name="schedule" label="Schedule" :icon="form.scheduleOn ? 'fas fa-clock' : 'fas fa-circle-notch'" />
          <q-tab v-if="!isNew" name="runs" label="Run history" icon="fas fa-list-alt" />
        </q-tabs>

        <q-separator />

        <q-banner v-if="!editorWritable" dense class="bg-blue-grey-1 text-blue-grey-10">
          <template #avatar><q-icon name="fas fa-eye" size="16px" /></template>
          Read only: your token can view transfers but not change them.
        </q-banner>
        <q-banner v-if="isNew && cloneOf" dense class="bg-blue-1 text-blue-10">
          <template #avatar><q-icon name="fas fa-clone" size="16px" /></template>
          A copy of {{ cloneOf.name }}, not saved yet. Its schedule is copied but switched off: switch it on on the Schedule tab. Groups and runs are not copied.
        </q-banner>

        <q-banner v-if="checked" dense class="bg-green-1 text-green-10">
          <template #avatar><q-icon name="fas fa-check-circle" size="16px" color="green" /></template>
          <div>The param is valid. Date tokens expand now (<strong>{{ toDateTimeString(checked.reference_time) }}</strong>) to:</div>
          <div class="q-ml-md">FileMask: <code>{{ checked.file_mask_expanded }}</code></div>
          <div v-if="checked.file_creation_date_expanded" class="q-ml-md">FileCreationDate: <code>{{ checked.file_creation_date_expanded }}</code></div>
          <div class="q-ml-md">{{ checked.sftp ? "SFTP source" : "Local source" }} <code>{{ checked.input_dir }}</code> &rarr; <code>{{ checked.output_dirs.join(", ") }}</code></div>
          <template #action><q-btn flat dense no-caps label="Dismiss" @click="checked = null" /></template>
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
                  :disable="!isNew && original.crontab.length > 0"
                  :hint="nameHint"
                  :rules="[(val) => NAME_PATTERN.test((val || '').trim()) || 'Letters, digits, dots, hyphens and underscores; it starts with a letter or digit']"
                  lazy-rules />

                <div>
                  <div class="text-caption text-grey-8 q-mb-xs">Kept in</div>
                  <q-btn-toggle
                    :model-value="form.where"
                    no-caps
                    unelevated
                    toggle-color="teal"
                    color="blue-grey-1"
                    text-color="blue-grey-8"
                    :options="[
                      { label: 'File in param_dir', value: 'file', icon: 'fas fa-file-alt', disable: !info.param_dir },
                      { label: 'Database', value: 'db', icon: 'fas fa-database', disable: !info.database_available },
                    ]"
                    @update:model-value="changeWhere" />
                  <div class="text-caption text-grey-7 q-mt-xs">
                    <template v-if="moving">Saving moves the param to {{ form.where === "db" ? "the database" : "a file in param_dir" }}; its schedule stays.</template>
                    <template v-else-if="form.where === 'file'">A <code>.param</code> file in <code>{{ info.param_dir || "[TRANSFER] param_dir (not set)" }}</code>.</template>
                    <template v-else>A row of the database. Only a param in the database can have a description and LogDatabase.</template>
                  </div>
                </div>

                <q-input v-if="form.where === 'db'" v-model="form.description" outlined label="Description" maxlength="500" />

                <div v-if="unknownCount">
                  <div class="text-subtitle2 text-deep-orange-9">Parameters rapo does not know</div>
                  <div class="text-caption text-grey-7 q-mb-xs">A typo or a parameter that was removed: rapo does not read them. Remove them with &minus;.</div>
                  <transfer-param-table v-model="form.items" :catalogue="catalogue" :editable="editorWritable" :storage="form.where" :group="UNKNOWN_GROUP" />
                </div>

                <div v-if="!isNew" class="q-gutter-y-xs">
                  <div class="text-subtitle2">Used by</div>
                  <div v-if="!usedAnywhere" class="text-grey-7">Nothing else names this transfer.</div>
                  <div v-if="original.groups.length">
                    <q-icon name="fas fa-layer-group" color="indigo-5" class="q-mr-xs" />Step of the group{{ original.groups.length === 1 ? "" : "s" }}
                    <span v-for="(group, index) in original.groups" :key="group.group_name"><template v-if="index">, </template><strong>{{ group.group_name }}</strong> (step {{ group.position }})</span>
                  </div>
                  <div v-if="original.jobs.length"><q-icon name="fas fa-cogs" color="blue-grey-6" class="q-mr-xs" />Run by the job{{ original.jobs.length === 1 ? "" : "s" }} <strong>{{ original.jobs.join(", ") }}</strong></div>
                  <div v-if="original.waiting_jobs.length || original.waiting_workflows.length">
                    <q-icon name="fas fa-hourglass-half" color="blue-grey-6" class="q-mr-xs" />Waited for by
                    <template v-if="original.waiting_jobs.length">the job{{ original.waiting_jobs.length === 1 ? "" : "s" }} <strong>{{ original.waiting_jobs.join(", ") }}</strong></template>
                    <template v-if="original.waiting_jobs.length && original.waiting_workflows.length"> and </template>
                    <template v-if="original.waiting_workflows.length">the workflow{{ original.waiting_workflows.length === 1 ? "" : "s" }} <strong>{{ original.waiting_workflows.join(", ") }}</strong></template>
                  </div>
                  <div v-for="entry in original.crontab" :key="entry.cron + entry.command">
                    <q-icon name="fas fa-terminal" color="blue-grey" class="q-mr-xs" />Started by the crontab: <code>{{ entry.cron }}</code>
                    <span class="text-grey-7"><template v-if="entry.script"> via {{ entry.script }}</template><template v-if="entry.user"> &middot; {{ entry.user }}</template></span>
                  </div>
                </div>
              </div>
            </q-tab-panel>

            <!-- One tab for each group of parameters of the catalogue. -->
            <q-tab-panel v-for="group in groups" :key="group" :name="group">
              <div class="q-ma-lg panel-width">
                <div class="text-caption text-grey-7 q-mb-sm">{{ groupHelp(group) }}</div>
                <transfer-param-table v-model="form.items" :catalogue="catalogue" :editable="editorWritable" :storage="form.where" :group="group" @update:model-value="checked = null" />
              </div>
            </q-tab-panel>

            <!-- Text -->
            <q-tab-panel name="text">
              <div class="q-ma-lg panel-width">
                <div class="text-caption text-grey-7 q-mb-sm">The param as it is saved: <code>Name:value</code>, one per line; <code>#</code> starts a comment. A change here shows on the other tabs, and theirs here; comments stay.</div>
                <q-input
                  v-model="form.text"
                  type="textarea"
                  outlined
                  spellcheck="false"
                  input-class="param-text"
                  :rows="20"
                  @update:model-value="checked = null" />
              </div>
            </q-tab-panel>

            <!-- Schedule -->
            <q-tab-panel name="schedule">
              <div class="q-ma-lg q-gutter-y-md">
                <q-toggle v-model="form.scheduleOn" label="Scheduled in rapo" />
                <div class="text-caption text-grey-7">
                  The transfer is started by the rapo scheduler and performed by rapo itself; the <code>file-transfer.py</code> script is not used. The schedule stays with the param when it is moved
                  between a file and the database. Switched off, the schedule is kept but does not start the transfer.
                </div>
                <q-banner v-if="original.crontab.length" dense class="bg-amber-1 text-amber-10">
                  <template #avatar><q-icon name="fas fa-exclamation-triangle" color="amber-8" size="xs" /></template>
                  This param is also started from the crontab:
                  <div v-for="entry in original.crontab" :key="entry.cron + entry.command" class="q-ml-md">
                    <code>{{ entry.cron }}</code> <span v-if="entry.script">via {{ entry.script }}</span><span v-else>directly</span>
                  </div>
                  Remove the crontab entry once rapo starts it, or the transfer runs twice.
                </q-banner>
                <template v-if="form.scheduleOn">
                  <schedule-edit-box ref="box" v-model="form.schedule" :cascade="false" />
                  <div class="text-grey-8"><q-icon name="fas fa-clock" color="teal" class="q-mr-xs" />{{ scheduleText }}</div>
                </template>
              </div>
            </q-tab-panel>

            <!-- Run history: open to a token that can only view, like the rest of the page outside the form. -->
            <q-tab-panel v-if="!isNew" name="runs" class="editor-panel-open q-pa-none">
              <transfer-runs-view :name="original.name" :live="tab === 'runs'" toolbar class="runs-panel" />
            </q-tab-panel>
          </q-tab-panels>

          <div class="editor-actions row items-center q-gutter-sm q-px-lg q-py-sm">
            <template v-if="editorWritable">
              <q-btn label="Save" color="primary" :loading="saving" @click="persist('close')">
                <q-tooltip anchor="top left" self="bottom left" :offset="[0, 5]">Save and return to the transfers</q-tooltip>
              </q-btn>
              <q-btn label="Apply" color="primary" outline :disable="!dirty || saving" @click="persist('stay')">
                <q-tooltip anchor="top left" self="bottom left" :offset="[0, 5]">Save and keep editing (Ctrl+S)</q-tooltip>
              </q-btn>
            </template>
            <q-btn label="Check" color="primary" flat icon="fas fa-clipboard-check" :loading="checking" :disable="!currentText().trim()" @click="check">
              <q-tooltip anchor="top left" self="bottom left" :offset="[0, 5]">Check the param and show what its date tokens expand to now, without saving</q-tooltip>
            </q-btn>
            <q-btn v-if="tab === 'text' && editorWritable" label="Insert example" color="primary" flat icon="fas fa-file-code" @click="insertExample" />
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
import TransferParamTable from "./TransferParamTable.vue";
import TransferRunsView from "./TransferRunsView.vue";
import { api, notifyError } from "../api";
import editorGuard from "../mixins/editorGuard";
import { escapeHtml, toDateTimeString } from "../utils/format";
import { scheduleToUnits } from "../utils/job";
import { defaultSchedule, describeSchedule, parseSchedule, scheduleUnits } from "../utils/schedule";
import { UNKNOWN_GROUP, applyParam, itemsOf, parseParam } from "../utils/transferParam";

const NAME_PATTERN = /^[A-Za-z0-9][A-Za-z0-9._-]{0,127}$/;

const GROUP_HELP = {
  Source: "Where the files come from and where they go. InputDir and OutputDir are required.",
  SFTP: "A source on an SFTP server instead of a local directory (SftpCheck:Y).",
  Filter: "Which files are taken: FileMask is a regular expression with date tokens, e.g. <YYYYMMDD-1d>.",
  Checks: "What a file must pass before it is taken: a stable size, a control file next to it.",
  Compression: "Gzip or gunzip on the way.",
  Archive: "A copy of each original file in an archive directory.",
  Log: "How much is logged and where.",
  Notification: "An e-mail when a transfer has errors.",
};

const EXAMPLE = `# Source: a local directory, or an SFTP server (SftpCheck:Y with SftpType, SftpHost, SftpUser and SftpPassFile or SftpKey)
InputDir:/data/in
SftpCheck:N
# Target directories (must exist), comma separated
OutputDir:/data/out
# Y copies the file, N moves it
KeepInput:Y
# A regular expression; <YYYYMMDD-1d> is yesterday
FileMask:^report_<YYYYMMDD-1d>\\.csv$
FileDateCheck:N
SubDirCheck:N
SizeCheck:N
CtlFileCheck:N
GzipInput:N
GzipOutput:N
ArchiveCheck:N
LogMode:Basic
LogDir:/data/log
LogFile:report.log
Notification:N
`;

function emptyForm(where) {
  return { name: "", where, description: "", text: "", items: [], scheduleOn: false, schedule: defaultSchedule() };
}

function emptyReferences() {
  return { groups: [], jobs: [], waiting_jobs: [], waiting_workflows: [], crontab: [] };
}

// The list the editor goes back to: the Transfers tab of the Jobs page, or the Transfers page for a token that may not
// open Jobs.
function listRoute(can) {
  return can("jobs", "view") ? { name: "jobs", query: { tab: "transfers" } } : { name: "transfers" };
}

// The editor of one transfer param: General (name, where it is kept, description), a tab for each group of
// parameters, the text of the param, its schedule in rapo and its runs. Saving an existing param renames it, moves it
// and writes it, in that order, as far as each changed. Like the other editors it asks before leaving unsaved
// changes, and Ctrl+S applies.
export default {
  mixins: [editorGuard],
  components: { EditorSkeleton, LoadErrorNotice, ScheduleEditBox, TransferParamTable, TransferRunsView },
  props: ["name"],
  data() {
    return {
      NAME_PATTERN,
      UNKNOWN_GROUP,
      ready: false,
      loadError: null,
      tab: ["general", "schedule", "runs"].includes(this.$route.query.tab) ? this.$route.query.tab : "general",
      catalogue: [],
      info: { param_dir: null, database_available: true },
      form: emptyForm("file"),
      // The lines of the text as last read or typed, so that the tables keep its comments.
      lines: [],
      // The param as saved: its name, place, schedule and what names it.
      original: { name: "", source: null, scheduleConfig: null, scheduleEnabled: false, ...emptyReferences() },
      // The param a new one is a copy of (Clone transfer), {name, scheduleConfig}, until it is saved.
      cloneOf: null,
      savedJson: "",
      saving: false,
      checking: false,
      checked: null,
      problem: null,
    };
  },
  computed: {
    // For mixins/editorGuard.
    editorWritable() {
      return this.$can("datasources", "edit");
    },
    editorNoun() {
      return "Transfer";
    },
    isNew() {
      return this.name === "new";
    },
    groups() {
      return [...new Set(this.catalogue.map((item) => item.group))];
    },
    unknownCount() {
      const known = new Set(this.catalogue.map((item) => item.name));
      return this.form.items.filter((item) => !known.has(item.name)).length;
    },
    renamed() {
      return !this.isNew && this.form.name.trim() !== this.original.name;
    },
    moving() {
      return !this.isNew && this.form.where !== this.original.source;
    },
    usedAnywhere() {
      const found = this.original;
      return found.groups.length || found.jobs.length || found.waiting_jobs.length || found.waiting_workflows.length || found.crontab.length;
    },
    nameHint() {
      if (!this.isNew && this.original.crontab.length) {
        return "Started by the crontab, which names its file: it is not renamed here";
      }
      if (this.renamed) {
        return `Saving renames it from ${this.original.name}; its schedule, runs, groups and the jobs that name it follow`;
      }
      return "Letters, digits, dots, hyphens and underscores";
    },
    scheduleText() {
      try {
        return describeSchedule(JSON.stringify(scheduleToUnits(this.form.schedule)));
      } catch (error) {
        return "";
      }
    },
    // What is compared to tell unsaved changes: the text as it would be saved, not how it is shown.
    snapshot() {
      const form = this.form;
      return JSON.stringify({
        name: form.name.trim(),
        where: form.where,
        description: form.where === "db" ? form.description : "",
        text: this.currentText(),
        scheduleOn: form.scheduleOn,
        schedule: form.scheduleOn ? scheduleToUnits(form.schedule) : null,
      });
    },
    dirty() {
      return this.ready && this.snapshot !== this.savedJson;
    },
  },
  watch: {
    // The Text tab and the tables are two views of one param: leaving one writes it into the other.
    tab(tab, before) {
      if (tab === "text" && before !== "text") {
        this.form.text = applyParam(this.lines, this.form.items);
      } else if (before === "text" && tab !== "text") {
        this.lines = parseParam(this.form.text);
        this.form.items = itemsOf(this.lines);
      }
    },
  },
  methods: {
    toDateTimeString,
    // A param in a file can not have the parameters only the database offers (LogDatabase): they are dropped when the
    // place is changed to a file; a new param (not a copy) gets them back with their default when it is changed to the
    // database. Only a change made here does this, not a param being loaded.
    changeWhere(where) {
      this.syncText();
      this.form.where = where;
      const only = this.catalogue.filter((item) => item.storage === "db");
      if (where === "file") {
        this.form.items = this.form.items.filter((item) => !only.some((entry) => entry.name === item.name));
      } else if (this.isNew && !this.cloneOf) {
        const have = new Set(this.form.items.map((item) => item.name));
        this.form.items = [...this.form.items, ...only.filter((entry) => !have.has(entry.name)).map((entry) => ({ name: entry.name, value: entry.default || "" }))];
      }
      if (this.tab === "text") {
        this.form.text = applyParam(this.lines, this.form.items);
      }
    },
    groupHelp(group) {
      return GROUP_HELP[group] || "";
    },
    groupCount(group) {
      const names = new Set(this.catalogue.filter((item) => item.group === group).map((item) => item.name));
      return this.form.items.filter((item) => names.has(item.name)).length;
    },
    // The param text as it would be saved now, from the Text tab or from the tables.
    currentText() {
      return this.tab === "text" ? this.form.text : applyParam(this.lines, this.form.items);
    },
    // The tables from the text, when the Text tab is the one being edited.
    syncText() {
      if (this.tab === "text") {
        this.lines = parseParam(this.form.text);
        this.form.items = itemsOf(this.lines);
      }
    },
    async initialLoad() {
      try {
        const [catalogue, table] = await Promise.all([api("get-transfer-catalogue", { loadingBar: false }), api("get-transfers", { loadingBar: false })]);
        this.catalogue = catalogue.parameters;
        this.info = { param_dir: table.param_dir, database_available: table.database_available };
        if (this.isNew && this.$route.query.clone) {
          this.loadClone(await api("get-transfer", { params: { name: this.$route.query.clone } }));
          this.ready = true;
          return;
        }
        if (this.isNew) {
          const where = this.info.param_dir ? "file" : "db";
          this.form = emptyForm(where);
          // Every parameter, with its default for the one that has it; those only the database can have are left out of a file.
          this.form.items = this.catalogue.filter((item) => !item.storage || item.storage === where).map((item) => ({ name: item.name, value: item.default || "" }));
          this.lines = [];
          this.original = { name: "", source: null, scheduleConfig: null, scheduleEnabled: false, ...emptyReferences() };
          this.markSaved();
          this.ready = true;
          return;
        }
        this.loadParam(await api("get-transfer", { params: { name: this.name } }));
        this.ready = true;
      } catch (error) {
        if (error.status === 404 && !this.isNew) {
          this.$q.notify({ type: "negative", message: `There is no transfer ${this.name}.` });
          this.$router.push(listRoute(this.$can));
          return;
        }
        this.loadError = error.message;
        notifyError("Failed to load the transfer.", error);
      }
    },
    reloadAfterError() {
      this.loadError = null;
      return this.initialLoad();
    },
    loadParam(param) {
      const config = param.schedule ? param.schedule.config : null;
      this.lines = parseParam(param.text);
      this.form = {
        name: param.param_name,
        where: param.source,
        description: param.description || "",
        text: param.text,
        items: itemsOf(this.lines),
        scheduleOn: Boolean(param.schedule && param.schedule.enabled && config && scheduleUnits(config)),
        schedule: config && scheduleUnits(config) ? parseSchedule(config) : defaultSchedule(),
      };
      const references = emptyReferences();
      Object.keys(references).forEach((key) => {
        references[key] = param[key] || [];
      });
      this.original = { name: param.param_name, source: param.source, scheduleConfig: config, scheduleEnabled: Boolean(param.schedule && param.schedule.enabled), ...references };
      this.checked = null;
      this.problem = null;
      this.cloneOf = null;
      this.$nextTick(() => this.markSaved());
    },
    // A new param as a copy of another (Clone transfer): its text with the comments, its place (the other one when that
    // is not available here), its description and its schedule, switched off so that the copy does not run on the
    // schedule of the original; the name gets _CLONE. Groups, runs and the crontab stay with the original. It has never
    // been saved, so it is unsaved at once.
    loadClone(param) {
      const config = param.schedule ? param.schedule.config : null;
      let where = param.source;
      if (where === "file" && !this.info.param_dir) {
        where = "db";
      } else if (where === "db" && !this.info.database_available) {
        where = "file";
      }
      this.lines = parseParam(param.text);
      let items = itemsOf(this.lines);
      if (where === "file") {
        // A param in a file can not log to the database.
        const only = new Set(this.catalogue.filter((item) => item.storage === "db").map((item) => item.name));
        items = items.filter((item) => !only.has(item.name));
      }
      this.form = {
        name: `${param.param_name}_CLONE`,
        where,
        description: param.description || "",
        text: param.text,
        items,
        scheduleOn: false,
        schedule: config && scheduleUnits(config) ? parseSchedule(config) : defaultSchedule(),
      };
      this.original = { name: "", source: null, scheduleConfig: null, scheduleEnabled: false, ...emptyReferences() };
      this.cloneOf = { name: param.param_name, scheduleConfig: config && scheduleUnits(config) ? config : null };
      this.savedJson = "";
    },
    markSaved() {
      this.savedJson = this.snapshot;
    },
    // A Yes/No question as a promise: true for OK.
    ask(title, message, okLabel, color = "teal") {
      return new Promise((resolve) => {
        this.$q
          .dialog({ title, message, html: true, cancel: true, persistent: true, ok: { label: okLabel, color, flat: true } })
          .onOk(() => resolve(true))
          .onCancel(() => resolve(false));
      });
    },
    // What can be seen without the server; a complaint switches to the tab it is about.
    validate() {
      const complain = (text, tab) => {
        this.$q.notify({ type: "negative", message: text });
        this.tab = tab;
        return false;
      };
      if (!NAME_PATTERN.test(this.form.name.trim())) {
        return complain("A param name has 1-128 letters, digits, dots, hyphens or underscores, and starts with a letter or a digit.", "general");
      }
      if (!this.currentText().trim()) {
        return complain("The param is empty.", "text");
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
    // Asks what a rename and a move need confirmed before anything is written; false when the user says no.
    async confirmChanges() {
      const plan = { renameConfirm: false, moveConfirm: false, moveWarnings: [] };
      const name = escapeHtml(this.original.name);
      if (this.renamed) {
        const found = this.original;
        const users = [...new Set([...found.jobs, ...found.waiting_jobs])].sort();
        const parts = [];
        if (users.length) {
          parts.push(`the job${users.length === 1 ? "" : "s"} <b>${escapeHtml(users.join(", "))}</b>`);
        }
        if (found.waiting_workflows.length) {
          parts.push(`the workflow${found.waiting_workflows.length === 1 ? "" : "s"} <b>${escapeHtml(found.waiting_workflows.join(", "))}</b>`);
        }
        if (parts.length) {
          const ok = await this.ask(
            "Rename a transfer that is named elsewhere",
            `<b>${name}</b> is named by ${parts.join(" and ")}. Renaming it to <b>${escapeHtml(this.form.name.trim())}</b> changes them too (a new version of each).`,
            "Rename"
          );
          if (!ok) {
            return null;
          }
          plan.renameConfirm = true;
        }
      }
      if (this.moving) {
        const target = this.form.where;
        let check;
        try {
          check = await api("check-move-transfer", { params: { name: this.original.name, target } });
        } catch (error) {
          notifyError(`Failed to check the move of ${this.original.name}.`, error);
          return null;
        }
        if (check.warnings.length) {
          const list = check.warnings.map((item) => `<div class="text-deep-orange-9 text-weight-bold q-mt-sm">${escapeHtml(item)}</div>`).join("");
          const ok = await this.ask("Move param: no logging", `Move <b>${name}</b> to ${target === "db" ? "the database" : "a file in param_dir"}?${list}`, "Move anyway", "deep-orange");
          if (!ok) {
            return null;
          }
          plan.moveConfirm = true;
          plan.moveWarnings = check.warnings;
        }
      }
      return plan;
    },
    // The writes; true when everything is saved. "leave": saved on leaving, the route guard goes on to where it was
    // going. A step that fails stops the rest, and the editor keeps what was done so far.
    async submit(mode) {
      this.syncText();
      this.saving = true;
      this.problem = null;
      const plan = this.isNew ? {} : await this.confirmChanges();
      if (!plan) {
        this.saving = false;
        return false;
      }
      let name = this.isNew ? this.form.name.trim() : this.original.name;
      try {
        if (this.isNew) {
          await api("save-transfer", { method: "POST", body: { name, text: this.currentText(), where: this.form.where, description: this.form.description, create: true } });
          if (this.form.scheduleOn) {
            await api("save-transfer-schedule", { method: "POST", body: { name, schedule: scheduleToUnits(this.form.schedule), enabled: true } });
          } else if (this.cloneOf && this.cloneOf.scheduleConfig) {
            // The schedule of the original, kept but off.
            await api("save-transfer-schedule", { method: "POST", body: { name, schedule: scheduleToUnits(this.form.schedule), enabled: false } });
          }
        } else {
          if (this.renamed) {
            const answer = await api("rename-transfer", { method: "POST", params: { name, new_name: this.form.name.trim(), confirm: plan.renameConfirm ? "true" : null } });
            name = answer.param_name;
            this.original.name = name;
          }
          if (this.moving) {
            await api("move-transfer", { method: "POST", params: { name, target: this.form.where, confirm: plan.moveConfirm ? "true" : null } });
            this.original.source = this.form.where;
            // The move set LogMode to None (no LogDir and LogFile in a file): the text saved next must say so too.
            if (plan.moveWarnings.some((item) => item.includes("LogMode is set to None"))) {
              this.setItem("LogMode", "None");
            }
          }
          await api("save-transfer", { method: "POST", body: { name, text: this.currentText(), where: this.form.where, description: this.form.description, create: false } });
          const units = this.form.scheduleOn ? scheduleToUnits(this.form.schedule) : null;
          const before = this.original.scheduleConfig ? scheduleUnits(this.original.scheduleConfig) : null;
          const scheduleChanged = this.form.scheduleOn !== this.original.scheduleEnabled || (this.form.scheduleOn && JSON.stringify(units) !== JSON.stringify(before));
          if (scheduleChanged && (this.form.scheduleOn || this.original.scheduleConfig)) {
            // Switched off, the schedule is kept as it was saved, only not started.
            await api("save-transfer-schedule", {
              method: "POST",
              body: { name, schedule: this.form.scheduleOn ? units : before, enabled: this.form.scheduleOn },
            });
          }
        }
      } catch (error) {
        this.saving = false;
        this.problem = error.message;
        notifyError("The transfer was not saved.", error);
        if (!this.isNew && name !== this.name) {
          // Renamed before the failure: the address follows, the edits stay.
          this.followAddress = true;
          await this.$router.replace({ name: "edit-transfer", params: { name } });
        }
        return false;
      }
      this.saving = false;
      if (mode === "close" || mode === "leave") {
        this.markSaved();
        this.$q.notify({ type: "positive", message: `Transfer ${name} was saved successfully.` });
        if (mode === "close") {
          this.$router.push(listRoute(this.$can));
        }
        return true;
      }
      const wasNew = this.isNew;
      this.$q.notify({ type: "positive", message: `Transfer ${name} was saved.` });
      if (wasNew || name !== this.name) {
        this.followAddress = true;
        await this.$router.replace({ name: "edit-transfer", params: { name } });
      }
      await this.reloadSaved(name);
      return true;
    },
    setItem(name, value) {
      const items = this.form.items.filter((item) => item.name !== name);
      this.form.items = [...items, { name, value }];
      if (this.tab === "text") {
        this.form.text = applyParam(this.lines, this.form.items);
      }
    },
    // The param as last saved (a conflict's Reload, and after Apply).
    async reloadSaved(name = this.original.name || this.name) {
      this.loadParam(await api("get-transfer", { params: { name } }));
      if (this.tab === "text") {
        this.form.text = applyParam(this.lines, this.form.items);
        this.$nextTick(() => this.markSaved());
      }
    },
    // The example replaces a text nobody has written yet (a new param with only the defaults), else it goes at the end.
    insertExample() {
      const defaults = applyParam([], this.catalogue.filter((item) => !item.storage || item.storage === this.form.where).map((item) => ({ name: item.name, value: item.default || "" })));
      const untouched = !this.form.text.trim() || (this.isNew && this.form.text.trim() === defaults.trim());
      this.form.text = untouched ? EXAMPLE : this.form.text.replace(/\n*$/, "\n\n") + EXAMPLE;
      this.checked = null;
    },
    async check() {
      if (this.checking) {
        return;
      }
      this.checking = true;
      this.checked = null;
      this.problem = null;
      try {
        this.checked = await api("validate-transfer", { method: "POST", body: { text: this.currentText() }, loadingBar: false });
      } catch (error) {
        this.problem = error.message;
      } finally {
        this.checking = false;
      }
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
    // The address changing after a rename or the first save of a new param is not leaving.
    if (this.followAddress) {
      this.followAddress = false;
      next();
      return;
    }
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
:deep(.param-text) {
  font-family: var(--rapo-font-mono);
  font-size: 13px;
}
/* The runs fill the height left below the tabs, with a floor for a short window. */
.runs-panel {
  height: calc(100vh - 360px);
  min-height: 420px;
}
</style>
