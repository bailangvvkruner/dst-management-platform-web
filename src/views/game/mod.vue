<template>
  <check
    :category="['game', 'room']"
    :other-height="otherHeight"
  >
    <div class="d-flex align-center flex-wrap ga-2">
      <v-tabs
        v-model="activeTabName"
        align-tabs="start"
        color="primary"
        show-arrows
        class="flex-grow-1"
      >
        <v-tab value="Download">
          {{ t('game.mod.download.tabName') }}
        </v-tab>
        <v-tab value="Setting">
          {{ t('game.mod.setting.tabName') }}
        </v-tab>
      </v-tabs>
      <div
        v-tooltip="t('game.mod.hideMode.tip')"
        class="d-flex align-center ga-2 mr-2"
      >
        <span class="text-body-2 text-medium-emphasis">
          {{ t('game.mod.hideMode.label') }}
        </span>
        <v-btn-toggle
          v-model="hideMode"
          mandatory
          divided
          density="compact"
          variant="outlined"
          color="primary"
          :disabled="hideModeLoading || hideModeSaving"
          @update:model-value="saveHideMode"
        >
          <v-btn
            value="hide"
            size="small"
          >
            {{ t('game.mod.hideMode.hide') }}
          </v-btn>
          <v-btn
            value="off"
            size="small"
          >
            {{ t('game.mod.hideMode.off') }}
          </v-btn>
          <v-btn
            value="auto"
            size="small"
          >
            {{ t('game.mod.hideMode.auto') }}
          </v-btn>
        </v-btn-toggle>
        <v-progress-circular
          v-if="hideModeLoading || hideModeSaving"
          indeterminate
          size="18"
          width="2"
          color="primary"
        />
      </div>
    </div>

    <v-tabs-window v-model="activeTabName">
      <v-tabs-window-item value="Download">
        <v-container
          fluid
          :height="calculateContainerSize()"
          width="100%"
          class="w-100"
          style="overflow-y: auto"
        >
          <download />
        </v-container>
      </v-tabs-window-item>
      <v-tabs-window-item value="Setting">
        <v-container
          fluid
          :height="calculateContainerSize()"
          width="100%"
          class="w-100"
          style="overflow-y: auto"
        >
          <add />
        </v-container>
      </v-tabs-window-item>
    </v-tabs-window>
  </check>
</template>

<script setup>
import { debounce } from "@/utils/tools"
import Download from "@/views/game/components/mod/download.vue"
import Add from "@/views/game/components/mod/add.vue"
import modApi from "@/api/mod"
import useGlobalStore from "@store/global.js"
import { showSnackbar } from "@/utils/snackbar"
import { useI18n } from "vue-i18n"

const globalStore = useGlobalStore()
const hideMode = ref('auto')
const hideModeLoading = ref(false)
const hideModeSaving = ref(false)
let lastSavedHideMode = 'auto'

const fetchHideMode = async () => {
  if (!globalStore.room.id) return
  hideModeLoading.value = true
  try {
    const response = await modApi.hideMode.get({ roomID: globalStore.room.id })
    const mode = response.data?.mode || 'auto'
    hideMode.value = mode
    lastSavedHideMode = mode
  } catch {
    // axios 拦截器已经提示错误
  } finally {
    hideModeLoading.value = false
  }
}

const saveHideMode = async mode => {
  if (!mode || mode === lastSavedHideMode || !globalStore.room.id) return
  hideModeSaving.value = true
  try {
    const response = await modApi.hideMode.put({
      roomID: globalStore.room.id,
      mode,
    })
    const savedMode = response.data?.mode || mode
    hideMode.value = savedMode
    lastSavedHideMode = savedMode
    showSnackbar(t('game.mod.hideMode.saved'))
  } catch {
    hideMode.value = lastSavedHideMode
  } finally {
    hideModeSaving.value = false
  }
}

onMounted(async () => {
  // 添加事件监听
  window.addEventListener('resize', handleResize)
  await fetchHideMode()
})

// 防抖处理resize事件
const handleResize = debounce(() => {
  windowHeight.value = window.innerHeight
}, 200)

// 在组件卸载时移除监听
onUnmounted(() => {
  window.removeEventListener('resize', handleResize)
})

const { t } = useI18n()
const activeTabName = ref('Download')
const otherHeight = 150

const calculateContainerSize = () => {
  // 64(navbar) + 37(tab header) + 20(card padding) + 16(card padding) = 137

  return Math.max(2, Math.floor(windowHeight.value - otherHeight))
}

const windowHeight = ref(window.innerHeight)
</script>
