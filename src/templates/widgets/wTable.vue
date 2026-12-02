<template>
  <span>
    <DataTable v-if="value && value.length > 0" :value="value" :showHeader="showHeader" >
      <Column v-for="column in getKeys()" :field="column" :key="column" :header="column">
        <template #body="slotProps">
          {{slotProps.data[column]}}
        </template>
      </Column>
    </DataTable>
    <p v-else>{{ emptyMessage }}</p>
    <RulesErrors :errors="errors"></RulesErrors>
  </span>

</template>

<script>

import _wTable from '@cupparis-lib/widgets/_wTable.vue'
import RulesErrors from "./RulesErrors.vue";
export default {
  name: "wTable",
  extends: _wTable,
  components : {RulesErrors}
}

</script>

