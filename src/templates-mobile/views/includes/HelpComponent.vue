<template>
  <span v-if="html != null" class="inline-flex shrink-0" @mousedown.stop @click.stop>
    <Button
      type="button"
      icon="fa fa-question-circle"
      text
      rounded
      size="small"
      severity="secondary"
      aria-label="Aiuto"
      @click="toggle"
    />
    <Popover ref="panel" :baseZIndex="zIndex">
      <div class="max-w-sm text-sm leading-snug" v-html="html"></div>
    </Popover>
  </span>
</template>

<script>
export default {
  name: "HelpComponent",
  props: {
    html: {
      type: String,
      default: null
    },
    zIndex: {
      type: Number,
      default: 0
    }
  },
  methods: {
    toggle(event) {
      this.$refs.panel.toggle(event);
    }
  }
}
</script>
