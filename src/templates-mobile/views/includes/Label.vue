<template>
  <label :for="field">
    <template v-if="widgetConfig && widgetConfig.helpDescription != null">
      {{ labelInfo.label || '&nbsp;' }}{{ labelInfo.required }}
      <HelpComponent
        :html="widgetConfig.helpDescription"
        :z-index="widgetConfig.inPopup ? (widgetConfig.zIndexPopup || 10000) : 0"
      />
    </template>
    <template v-else>
      {{ labelInfo.label || '&nbsp;' }}{{ labelInfo.required }}
    </template>
  </label>
</template>

<script>
import HelpComponent from "./HelpComponent.vue";

export default {
  name: "Label",
  components: {HelpComponent},
  props: {
    field: String,
    labelInfo: Object,
    widgetConfig: Object,
  },
}
</script>
