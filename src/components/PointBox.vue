<template>
  <div class="container">
    <h2>Marker Board</h2>

    <div class="actions">
      <button @click="undo" :disabled="markers.length === 0">
        Undo
      </button>

      <button @click="redo" :disabled="redoStack.length === 0">
        Redo
      </button>
    </div>

    <div class="board" @click="addMarker" ref="boardRef">
      <div
        v-for="marker in markers"
        :key="marker.id"
        class="marker"
        :style="{
          left: marker.x + 'px',
          top: marker.y + 'px',
        }"
        @mouseenter="showTooltip(marker)"
        @mouseleave="hideTooltip"
      />
    </div>

    <div
      v-if="tooltip.visible"
      class="tooltip"
      :style="{
        left: tooltip.pageX + 'px',
        top: tooltip.pageY + 'px',
      }"
    >
      X: {{ tooltip.x }} <br />
      Y: {{ tooltip.y }}
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";

interface Marker {
  id: number;
  x: number;
  y: number;
}

const markers = ref<Marker[]>([]);
const redoStack = ref<Marker[]>([]);
const boardRef = ref<HTMLDivElement | null>(null);

let markerId = 1;

const tooltip = ref({
  visible: false,
  x: 0,
  y: 0,
  pageX: 0,
  pageY: 0,
});

const addMarker = (event: MouseEvent) => {
  const board = boardRef.value;

  if (!board) return;

  const rect = board.getBoundingClientRect();

  const x = Math.round(event.clientX - rect.left);
  const y = Math.round(event.clientY - rect.top);

  markers.value.push({
    id: markerId++,
    x,
    y,
  });

  // Clear redo history after new action
  redoStack.value = [];
};

const undo = () => {
  if (markers.value.length === 0) return;

  const removed = markers.value.pop();

  if (removed) {
    redoStack.value.push(removed);
  }
};

const redo = () => {
  if (redoStack.value.length === 0) return;

  const marker = redoStack.value.pop();

  if (marker) {
    markers.value.push(marker);
  }
};

const showTooltip = (marker: Marker) => {
  tooltip.value = {
    visible: true,
    x: marker.x,
    y: marker.y,
    pageX: marker.x + 120,
    pageY: marker.y + 120,
  };
};

const hideTooltip = () => {
  tooltip.value.visible = false;
};
</script>

<style scoped>
.container {
  padding: 20px;
  font-family: Arial, sans-serif;
}

.actions {
  display: flex;
  gap: 10px;
  margin-bottom: 16px;
}

button {
  padding: 8px 16px;
  cursor: pointer;
}

.board {
  width: 700px;
  height: 450px;
  border: 2px solid #d1d5db;
  background: #f8fafc;
  position: relative;
  cursor: crosshair;
  border-radius: 8px;
}

.marker {
  position: absolute;
  width: 12px;
  height: 12px;
  background: #ef4444;
  border-radius: 50%;
  transform: translate(-50%, -50%);
  cursor: pointer;
}

.tooltip {
  position: fixed;
  background: #1e293b;
  color: white;
  padding: 8px 12px;
  border-radius: 6px;
  font-size: 13px;
  pointer-events: none;
  z-index: 1000;
}
</style>