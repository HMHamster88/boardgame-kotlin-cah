<template>
    <span class="game-icon-badge" :style="badgeStyle" aria-hidden="true">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round">
            <rect x="7" y="4" width="11" height="15" rx="2" transform="rotate(5 12 12)" />
            <rect x="5" y="6" width="11" height="15" rx="2" transform="rotate(-6 10 13)" />
            <path d="M9.5 11.5h4M9 15h3" />
        </svg>
    </span>
</template>

<script setup lang="ts">
import { computed } from 'vue';

const props = defineProps({
    size: {
        type: Number,
        default: 40
    }
});

const badgeStyle = computed(() => ({
    width: `${props.size}px`,
    height: `${props.size}px`,
    borderRadius: `${Math.max(8, Math.round(props.size * 0.31))}px`
}));
</script>

<style scoped>
.game-icon-badge {
    display: grid;
    place-items: center;
    flex: 0 0 auto;
    color: #fff;
    background: linear-gradient(145deg, #8a62c7, #6342a1);
    box-shadow: inset 0 1px 0 rgba(255, 255, 255, .32), 0 4px 10px rgba(99, 66, 161, .26);
}

.game-icon-badge svg {
    width: 56%;
    height: 56%;
    display: block;
}
</style>
