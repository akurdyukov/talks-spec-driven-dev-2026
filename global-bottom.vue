<template>
  <!-- slide number on every slide except the title slide -->
  <div
    v-if="$nav.currentPage > 1"
    class="abs-br mr-3 mb-2 px-2 py-0.5 rounded text-xs font-mono text-white bg-black/40"
  >
    {{ $nav.currentPage }} / {{ $nav.total }}
  </div>
</template>
