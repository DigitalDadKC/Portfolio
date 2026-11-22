<script setup lang="ts">
import { computed, ref } from 'vue'
import AuthenticatedLayout from '@/layouts/AuthenticatedLayout.vue'
import { Head } from '@inertiajs/vue3';
import CategoryPanel from './components/CategoryPanel.vue'
import ClausePanel from './components/ClausePanel.vue'

interface ClauseCategory {
    id: number
    name: string
    slug: string
    clauses_count: number
}

interface StandardClause {
    id: number
    category_id: number
    name: string
    content: string
    is_active: boolean
}

const props = defineProps<{
    clauseCategories: ClauseCategory[]
    standardClauses: StandardClause[]
}>()

const selectedCategoryId = ref<number | null>(1)

const selectedCategory = computed(() =>
    props.clauseCategories.find(
        category => category.id === selectedCategoryId.value
    ) ?? null
)

const selectedCategoryIndex = computed(() => {
    return props.clauseCategories.map(c => c.id).indexOf(selectedCategoryId.value)+1
})

const selectedClauses = computed(() =>
    props.standardClauses.filter(
        clause => clause.clause_category_id === selectedCategoryId.value
    )
)

function selectCategory(id: number) {
    selectedCategoryId.value = id
}
</script>


<template>
    <Head title="Standard Clauses" />

    <AuthenticatedLayout>
        <template #header>
            <h2 class="font-semibold text-xl text-gray-800 dark:text-gray-200 leading-tight text-center">
                Standard Contract
            </h2>
        </template>

        <div class="w-full max-w-none px-4 py-6 sm:px-6 lg:px-8 xl:px-10">

            <div class="mb-8">
                <h1 class="text-2xl font-semibold tracking-tight">
                    Clause Library
                </h1>

                <p class="text-sm text-muted-foreground mt-2">
                    Manage reusable contractual clauses and categories.
                </p>
            </div>

            <div class="grid w-full grid-cols-1 gap-6 xl:grid-cols-[360px_minmax(0,1fr)]">

                <div class="w-full min-w-0">
                    <CategoryPanel
                        :clauseCategories="clauseCategories"
                        :selected-category-id="selectedCategoryId"
                        @select="selectCategory"
                    />
                </div>

                <div class="w-full min-w-0">
                    <ClausePanel
                        :category="selectedCategory"
                        :clauses="selectedClauses"
                        :selected-category-index="selectedCategoryIndex"
                    />
                </div>

            </div>
        </div>
    </AuthenticatedLayout>
</template>
