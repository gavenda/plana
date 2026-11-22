<script setup lang="ts">
import { IconButton, Menu, MenuItem, Tooltip } from 'tailwind-material3'

import { QUEUE_PLACES, type MusicQueueType } from '@/lib/music'

/**
 * A track's "Play with Vivy" button on the Music page's stats, opening a menu of where in the
 * queue it goes. The page plays it in the voice channel picked in its Queue dialog.
 */
defineProps<{
  /** The track's title, for the button's and the menu's accessible names. */
  title: string
  disabled?: boolean
}>()

defineEmits<{ play: [queueType: MusicQueueType] }>()
</script>

<template>
  <Menu :label="`Play “${title}” with Vivy`" placement="bottom-end">
    <template #anchor="{ toggle, props: anchorProps }">
      <Tooltip text="Play with Vivy">
        <IconButton
          v-bind="anchorProps"
          :label="`Play “${title}” with Vivy`"
          variant="standard"
          width="narrow"
          :disabled="disabled"
          @click="toggle"
        >
          <span class="icon [--icon-size:20px]" aria-hidden="true">queue_music</span>
        </IconButton>
      </Tooltip>
    </template>
    <MenuItem v-for="place in QUEUE_PLACES" :key="place.type" @click="$emit('play', place.type)">
      <template #icon>
        <span class="icon [--icon-size:20px]" aria-hidden="true">{{ place.icon }}</span>
      </template>
      {{ place.label }}
    </MenuItem>
  </Menu>
</template>
