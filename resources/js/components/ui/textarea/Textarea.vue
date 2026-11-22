<script setup>
import { useVModel } from "@vueuse/core";
import { cn } from "@/lib/utils";

const props = defineProps({
  class: { type: null, required: false },
  defaultValue: { type: [String, Number], required: false },
  modelValue: { type: [String, Number], required: false },
});

const emits = defineEmits(["update:modelValue"]);

const modelValue = useVModel(props, "modelValue", emits, {
  passive: true,
  defaultValue: props.defaultValue,
});
</script>

<template>
  <textarea
    v-model="modelValue"
    data-slot="textarea"
    :class="
      cn(
        'placeholder:text-muted-foreground selection:bg-light-quatrenary selection:text-primary-foreground border-input flex h-9 w-full min-w-0 rounded-md border bg-white dark:bg-dark-primary px-3 py-1 text-base shadow-xs transition-[color,box-shadow] outline-none disabled:cursor-not-allowed disabled:opacity-60 disabled:bg-light-secondary disabled:dark:bg-dark-quatrenary disabled:text-red-500 md:text-sm',
        props.class,
      )
    "
  />
</template>
