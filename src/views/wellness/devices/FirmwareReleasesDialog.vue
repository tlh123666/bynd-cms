<template>
  <ElDialog
    v-model="visible"
    :title="t('firmware.title')"
    width="min(960px, 94vw)"
    :close-on-click-modal="false"
    :close-on-press-escape="!publishing"
    :show-close="!publishing"
    @open="loadModels"
  >
    <ElAlert :title="t('firmware.capability')" type="info" :closable="false" show-icon />

    <div v-if="!editing" class="firmware-toolbar">
      <ElSelect
        v-model="filterModel"
        :loading="loadingModels"
        :placeholder="t('firmware.allModels')"
        clearable
        filterable
        class="model-filter"
        @change="page = 1"
      >
        <ElOption
          v-for="model in models"
          :key="model.id"
          :value="model.id"
          :label="modelLabel(model)"
        />
      </ElSelect>
      <div class="firmware-actions">
        <ElButton @click="reload">{{ t('firmware.reload') }}</ElButton>
        <ElButton v-if="canPublish" type="primary" :disabled="!models.length" @click="startEditing">
          {{ t('firmware.newRelease') }}
        </ElButton>
      </div>
    </div>

    <template v-if="!editing">
      <ElAlert
        v-if="listError || modelsError"
        :title="t('firmware.loadFailed')"
        type="error"
        :closable="false"
      />
      <ElTable v-loading="loading" :data="releases" row-key="id" :empty-text="t('firmware.empty')">
        <ElTableColumn type="expand">
          <template #default="{ row }">
            <ElDescriptions class="release-details" :column="1" border>
              <ElDescriptionsItem :label="t('firmware.downloadUrl')">{{
                row.downloadUrl
              }}</ElDescriptionsItem>
              <ElDescriptionsItem label="SHA-256">{{ row.sha256 }}</ElDescriptionsItem>
              <ElDescriptionsItem :label="t('firmware.releaseNotes')">{{
                row.releaseNotes || '—'
              }}</ElDescriptionsItem>
            </ElDescriptions>
          </template>
        </ElTableColumn>
        <ElTableColumn :label="t('firmware.model')" min-width="200">
          <template #default="{ row }"
            >{{ row.modelName }} · {{ row.manufacturer }} {{ row.modelCode }}</template
          >
        </ElTableColumn>
        <ElTableColumn :label="t('firmware.hardware')" prop="hardwareRevision" min-width="145" />
        <ElTableColumn :label="t('firmware.version')" prop="version" min-width="110" />
        <ElTableColumn :label="t('firmware.sizeBytes')" min-width="130">
          <template #default="{ row }">{{ numberFormat.format(row.sizeBytes) }}</template>
        </ElTableColumn>
        <ElTableColumn :label="t('firmware.publishedAt')" min-width="180">
          <template #default="{ row }">{{ formatDateTime(row.publishedAt, locale) }}</template>
        </ElTableColumn>
      </ElTable>
      <ElPagination
        v-model:current-page="page"
        :page-size="pageSize"
        :total="total"
        layout="prev, pager, next"
        class="firmware-pagination"
        hide-on-single-page
      />
    </template>

    <ElForm
      v-else
      ref="releaseForm"
      :model="form"
      :rules="rules"
      label-position="top"
      :disabled="publishing"
      class="release-form"
      @submit.prevent="submit"
    >
      <ElFormItem :label="t('firmware.model')" prop="deviceModelId">
        <ElSelect v-model="form.deviceModelId" filterable>
          <ElOption
            v-for="model in models"
            :key="model.id"
            :value="model.id"
            :label="modelLabel(model)"
          />
        </ElSelect>
      </ElFormItem>
      <ElFormItem :label="t('firmware.hardware')" prop="hardwareRevision">
        <ElInput v-model.trim="form.hardwareRevision" :maxlength="64" />
        <span class="field-hint">{{ t('firmware.hardwareHint') }}</span>
      </ElFormItem>
      <ElFormItem :label="t('firmware.version')" prop="version">
        <ElInput v-model.trim="form.version" placeholder="0.0.8.8" :maxlength="20" />
      </ElFormItem>
      <ElFormItem :label="t('firmware.downloadUrl')" prop="downloadUrl">
        <ElInput v-model.trim="form.downloadUrl" placeholder="https://" :maxlength="2048" />
      </ElFormItem>
      <ElFormItem label="SHA-256" prop="sha256">
        <ElInput v-model.trim="form.sha256" :maxlength="64" />
      </ElFormItem>
      <ElFormItem :label="t('firmware.sizeBytes')" prop="sizeBytes">
        <ElInputNumber
          v-model="form.sizeBytes"
          :min="1"
          :max="maxPackageSize"
          :precision="0"
          :controls="false"
        />
      </ElFormItem>
      <ElFormItem :label="t('firmware.releaseNotes')">
        <ElInput
          v-model="form.releaseNotes"
          type="textarea"
          :rows="3"
          :maxlength="12000"
          show-word-limit
        />
      </ElFormItem>
      <div class="firmware-actions">
        <ElButton :disabled="publishing" @click="editing = false">{{
          t('common.cancel')
        }}</ElButton>
        <ElButton type="primary" native-type="submit" :loading="publishing">{{
          t('firmware.publish')
        }}</ElButton>
      </div>
    </ElForm>
  </ElDialog>
</template>

<script setup lang="ts">
  import { computed, reactive, ref, watch } from 'vue'
  import { useI18n } from 'vue-i18n'
  import { ElMessage, ElMessageBox, type FormInstance, type FormRules } from 'element-plus'
  import { useUserStore } from '@/store/modules/user'
  import {
    fetchDeviceFirmwareModels,
    fetchDeviceFirmwareReleases,
    publishDeviceFirmware,
    type DeviceFirmwareModel,
    type DeviceFirmwareRelease,
    type PublishFirmwareInput
  } from '@/api/device'
  import { formatDateTime } from '../shared'

  const visible = defineModel<boolean>({ required: true })
  const { t, locale } = useI18n()
  const canPublish = computed(() => useUserStore().getUserInfo.roles?.includes('R_SUPER'))
  const numberFormat = computed(() => new Intl.NumberFormat(locale.value))
  const models = ref<DeviceFirmwareModel[]>([])
  const releases = ref<DeviceFirmwareRelease[]>([])
  const total = ref(0)
  const page = ref(1)
  const filterModel = ref('')
  const loading = ref(false)
  const loadingModels = ref(false)
  const listError = ref(false)
  const modelsError = ref(false)
  const publishing = ref(false)
  const editing = ref(false)
  const releaseForm = ref<FormInstance>()
  const pageSize = 20
  const maxPackageSize = 268435456
  let listRequest = 0

  type FirmwareForm = Omit<PublishFirmwareInput, 'sizeBytes'> & { sizeBytes?: number }

  const emptyForm = (): FirmwareForm => ({
    deviceModelId: filterModel.value || '',
    hardwareRevision: '',
    version: '',
    downloadUrl: '',
    sha256: '',
    sizeBytes: undefined,
    releaseNotes: ''
  })
  const form = reactive(emptyForm())
  const rules = computed<FormRules<FirmwareForm>>(() => ({
    deviceModelId: [{ required: true, message: t('firmware.required') }],
    hardwareRevision: [{ required: true, whitespace: true, message: t('firmware.required') }],
    version: [
      {
        required: true,
        pattern: /^(?:\d{1,6}\.\d{1,6}\.\d{1,6}|[\da-f]{1,2}(?:\.[\da-f]{1,2}){3})$/i,
        message: t('firmware.invalidVersion')
      }
    ],
    downloadUrl: [
      {
        required: true,
        validator: (_rule, value: string, callback) => {
          try {
            const url = new URL(value)
            if (
              /^https:\/\//.test(value) &&
              url.hostname &&
              !url.username &&
              !url.password &&
              !value.includes('#')
            ) {
              callback()
              return
            }
          } catch {
            // Invalid URLs use the same validation message.
          }
          callback(new Error(t('firmware.invalidUrl')))
        }
      }
    ],
    sha256: [{ required: true, pattern: /^[a-f\d]{64}$/i, message: t('firmware.invalidChecksum') }],
    sizeBytes: [
      {
        required: true,
        type: 'integer',
        min: 1,
        max: maxPackageSize,
        message: t('firmware.invalidSize')
      }
    ]
  }))

  const modelLabel = (model: DeviceFirmwareModel) =>
    `${model.displayName} · ${model.manufacturer} ${model.modelCode}`

  async function loadModels() {
    if (loadingModels.value) return
    loadingModels.value = true
    modelsError.value = false
    try {
      models.value = await fetchDeviceFirmwareModels()
    } catch {
      modelsError.value = true
    } finally {
      loadingModels.value = false
    }
  }

  async function loadReleases() {
    const request = ++listRequest
    loading.value = true
    listError.value = false
    try {
      const response = await fetchDeviceFirmwareReleases({
        page: page.value,
        pageSize,
        deviceModelId: filterModel.value || undefined
      })
      if (request !== listRequest) return
      releases.value = response.items
      total.value = response.total
    } catch {
      if (request === listRequest) listError.value = true
    } finally {
      if (request === listRequest) loading.value = false
    }
  }

  watch([visible, page, filterModel], ([open]) => {
    if (open) void loadReleases()
    else editing.value = false
  })

  function reload() {
    void loadModels()
    void loadReleases()
  }

  function startEditing() {
    Object.assign(form, emptyForm())
    editing.value = true
  }

  async function submit() {
    if (publishing.value || !canPublish.value || !releaseForm.value) return
    publishing.value = true
    try {
      await releaseForm.value.validate()
    } catch {
      publishing.value = false
      return
    }
    try {
      const model = models.value.find((entry) => entry.id === form.deviceModelId)
      const { sizeBytes } = form
      if (!model || sizeBytes === undefined) return
      await ElMessageBox.confirm(
        t('firmware.confirmPublish', {
          version: form.version,
          model: modelLabel(model),
          hardware: form.hardwareRevision
        }),
        t('firmware.publish'),
        {
          type: 'warning',
          confirmButtonText: t('firmware.publish'),
          cancelButtonText: t('common.cancel')
        }
      )
      await publishDeviceFirmware({ ...form, sizeBytes })
      ElMessage.success(t('firmware.published'))
      editing.value = false
      if (page.value === 1 && filterModel.value === form.deviceModelId) await loadReleases()
      else {
        page.value = 1
        filterModel.value = form.deviceModelId
      }
    } catch {
      // The shared HTTP client reports API errors. Keep the form open for editing or retry.
    } finally {
      publishing.value = false
    }
  }
</script>

<style scoped lang="scss">
  .firmware-toolbar,
  .firmware-actions {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 8px;
  }

  .firmware-toolbar {
    justify-content: space-between;
    margin: 16px 0;
  }

  .model-filter {
    width: min(100%, 320px);
  }
  .release-details {
    margin: 8px 16px;
    overflow-wrap: anywhere;
    white-space: pre-wrap;
  }
  .firmware-pagination {
    justify-content: flex-end;
    margin-top: 12px;
  }
  .release-form {
    margin-top: 16px;
  }
  .release-form .firmware-actions {
    justify-content: flex-end;
  }
  .field-hint {
    color: var(--el-text-color-secondary);
    font-size: 12px;
  }
</style>
