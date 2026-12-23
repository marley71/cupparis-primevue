<template>
  <span>
    <input type="hidden" :name="name" :value="value">
    <InputGroup>
      <Select class="w-full" :name="name" v-model="value" :options="options"
                option-label="label" option-value="id"
                :placeholder="placeholder || translate('app.seleziona')"
                v-bind="extraBind" @change="change" :disabled="disabled()" @show="onShow">
        <template #value="slotProps">
          <div v-if="slotProps.value"
               :class="'select-button-option select-button-option-'+name+ ' select-button-option-'+name+'-'+slotProps.value"
          >
            {{ domainValues[slotProps.value]?domainValues[slotProps.value]:slotProps.value }}

            <!--                    v-html="slotProps.value.label"-->
          </div>
          <span v-else-if="! (slotProps.value in Object.values(domainValues))">
              {{ slotProps.placeholder }}
          </span>
        </template>
        <template #option="slotProps">
          <div
              :class="'select-button-option select-button-option-'+name+ ' select-button-option-'+name+'-'+slotProps.option.id"
              v-html="slotProps.option.label">
          </div>
        </template>
      </Select>
      <Button size="small" icon="fa fa-plus" @click="add" v-if="addButton"/>
    </InputGroup>
    <RulesErrors :errors="errors"></RulesErrors>
  </span>
</template>

<script>

import _wSelect from '@cupparis-lib/widgets/_wSelect.vue'
import RulesErrors from "./RulesErrors.vue";
export default {
  name: "wSelect",
  extends: _wSelect,
  components : {RulesErrors},
  methods: {
    onShow() {
      // in popup  devo aumentare lo z-index altrimenti capita di sotto
      if (this.inPopup) {
        document.querySelector('.p-select-overlay').style['z-index'] = this.zIndexPopup;
      }
    }
  }
}

</script>

