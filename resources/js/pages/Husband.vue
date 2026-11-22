
<script setup lang="ts">
import { ref, computed } from 'vue'
import { router } from '@inertiajs/vue3'
import GuestLayout from '@/layouts/GuestLayout.vue'
import ProjectHeader from '@/components/ProjectHeader.vue'
import { Landmark, Pencil, Trash2, X } from '@lucide/vue'
import { Input } from '@/components/ui/input'
import { Button } from '@/components/ui/button'
import DatePicker from '@/components/DatePicker.vue'
import { useDateFormat } from '@vueuse/core'

interface Favor {
    id: number
    favor: string
    date: string | null
}

const props = defineProps<{
    favors: Favor[]
}>()

const favor = ref('')
const date = ref('')
const editingFavor = ref<number | null>(null)

const submit = () => {
    const data = {
        favor: favor.value,
        date: date.value || null,
    }

    if (editingFavor.value) {
        router.patch(route('husband.update', editingFavor.value), data, {
            preserveScroll: true,
            onSuccess: () => resetForm(),
        })
    } else {
        router.post(route('husband.store'), data, {
            preserveScroll: true,
            onSuccess: () => resetForm(),
        })
    }
}

const editFavor = (item: Favor) => {
    editingFavor.value = item.id
    favor.value = item.favor
    date.value = item.date ?? ''
}

const resetForm = () => {
    favor.value = ''
    date.value = ''
    editingFavor.value = null
}

const deleteFavor = (id: number) => {
    if (!confirm('Are you sure you want to delete this favor?')) return

    router.delete(route('husband.destroy', id), {
        preserveScroll: true,
        onSuccess: () => {
            if (editingFavor.value === id) {
                resetForm()
            }
        },
    })
}

const groupedFavors = computed(() => {
    const groups = new Map<string, Favor[]>()

    for (const item of props.favors) {
        // slice(0, 10) handles both "2026-11-13" and "2026-11-13T00:00:00.000000Z"
        const key = item.date ? item.date.slice(0, 10) : 'none'
        if (!groups.has(key)) groups.set(key, [])
        groups.get(key)!.push(item)
    }

    return [...groups]
        .map(([key, items]) => ({
            key,
            label: key === 'none'
                ? 'No date'
                : useDateFormat(key, 'dddd, MMMM D, YYYY').value,
            items,
        }))
        // newest date first, undated favors last (databases disagree on where NULLs go)
        .sort((a, b) => {
            if (a.key === 'none') return 1
            if (b.key === 'none') return -1
            return b.key.localeCompare(a.key)
        })
})
</script>

<template>
    <GuestLayout title="Husband Duties">
        <main class="mx-auto max-w-[1600px] space-y-8 px-4 py-8 sm:px-6 lg:px-10 lg:py-10">
            <div class="mx-auto max-w-7xl space-y-8">

                <ProjectHeader
                    title="Husband Favors"
                    subtitle="husband duties"
                    :total="props.favors.length"
                    total_category="favors"
                >
                    Log of nice things I have done for my wife lately

                    <template #icon>
                        <Landmark class="size-5" />
                    </template>
                </ProjectHeader>

                <div class="flex flex-wrap gap-2">
                    <Input
                        v-model="favor"
                        placeholder="Enter favor"
                        class="flex-1"
                    />

                    <DatePicker v-model="date" />

                    <Button @click="submit">
                        {{ editingFavor ? 'Update' : 'Save' }}
                    </Button>

                    <Button
                        v-if="editingFavor"
                        variant="outline"
                        @click="resetForm"
                    >
                        <X class="size-4" />
                        Cancel
                    </Button>
                </div>

                <div class="space-y-6">
                    <section
                        v-for="group in groupedFavors"
                        :key="group.key"
                        class="space-y-2"
                    >
                        <h2 class="text-sm font-semibold text-muted-foreground">
                            {{ group.label }}
                            <span class="font-normal">({{ group.items.length }})</span>
                        </h2>

                        <div
                            v-for="item in group.items"
                            :key="item.id"
                            class="flex items-center justify-between gap-4 rounded-lg border p-4"
                            :class="editingFavor === item.id ? 'border-primary bg-muted' : ''"
                        >
                            <div class="min-w-0 flex-1 font-medium">
                                {{ item.favor }}
                            </div>

                            <div class="flex shrink-0 gap-2">
                                <Button
                                    variant="outline"
                                    size="icon"
                                    @click="editFavor(item)"
                                    title="Edit favor"
                                >
                                    <Pencil class="size-4" />
                                </Button>

                                <Button
                                    variant="destructive"
                                    size="icon"
                                    @click="deleteFavor(item.id)"
                                    title="Delete favor"
                                >
                                    <Trash2 class="size-4" />
                                </Button>
                            </div>
                        </div>
                    </section>
                </div>

            </div>
        </main>
    </GuestLayout>
</template>
