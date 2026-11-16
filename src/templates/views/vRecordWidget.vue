<template>
  <template v-if="labelInfo.position==='float'">
    <span class="p-float-label">
         <component :is="widgetConfig.type" :ref="field"
                    :conf="widgetConfig"></component>
         <Label :field="field" :labelInfo="labelInfo" :widgetConfig="widgetConfig" />
     </span>
  </template>
  <template v-else>

    <Label class="labelRecord labelTop" :field="field" :labelInfo="labelInfo" :widgetConfig="widgetConfig"
           v-if="labelInfo.position=='top'" />
    <div class="">
      <component :is="widgetConfig.type" :ref="field" :conf="widgetConfig"></component>
    </div>
    <Label class="labelRecord labelBottom" :field="field" :labelInfo="labelInfo" :widgetConfig="widgetConfig"
           v-if="labelInfo.position=='bottom'" />
  </template>
</template>

<script>

import Label from "./includes/Label.vue";

export default {
  name: "v-record-widget",
  components: {Label},
  props: {
    field: String,
    labelInfo: Object,
    widgetConfig: Object,
  },

}

</script>
