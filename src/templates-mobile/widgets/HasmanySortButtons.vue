<template>
  <div class="hasmany-sort-buttons" role="group" :aria-label="ariaLabel">
    <Button
      type="button"
      class="p-button-text p-button-sm hasmany-sort-btn"
      icon="fa fa-chevron-up"
      :disabled="!canMoveUp"
      title="Sposta su"
      :aria-label="moveUpLabel"
      @click="$emit('move-up')"
    />
    <Button
      type="button"
      class="p-button-text p-button-sm hasmany-sort-btn"
      icon="fa fa-chevron-down"
      :disabled="!canMoveDown"
      title="Sposta giù"
      :aria-label="moveDownLabel"
      @click="$emit('move-down')"
    />
    <span
      v-if="position"
      class="hasmany-sort-position"
      :title="positionLabel"
      :aria-label="positionLabel"
    >#{{ position }}</span>
  </div>
</template>

<script>
export default {
  name: 'HasmanySortButtons',
  props: {
    position: {
      type: Number,
      default: 0,
    },
    canMoveUp: {
      type: Boolean,
      default: false,
    },
    canMoveDown: {
      type: Boolean,
      default: false,
    },
    ariaLabel: {
      type: String,
      default: 'Ordina elemento',
    },
    moveUpLabel: {
      type: String,
      default: 'Sposta su',
    },
    moveDownLabel: {
      type: String,
      default: 'Sposta giù',
    },
  },
  emits: ['move-up', 'move-down'],
  computed: {
    positionLabel() {
      return `Posizione ${this.position}`;
    },
  },
};
</script>

<style scoped>
.hasmany-sort-position {
  display: block;
  width: 2rem;
  min-width: 2rem;
  margin-top: 2px;
  text-align: center;
  font-size: 0.8rem;
  font-weight: 600;
  line-height: 1.1;
  color: var(--text-color-secondary, #6b7280);
  user-select: none;
}
</style>
