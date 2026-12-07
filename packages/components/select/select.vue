<script setup lang="ts">
import { createName } from '../../utils/index';
import { selectProps, SelectProps, SelectOptionsType } from './types';

import { ref, watch, nextTick, computed, onMounted, useTemplateRef, shallowRef, toRaw } from 'vue';

import Popover from '../components/popover/popover.vue';
import Arrow from './icon/arrow.vue';
import Search from './icon/search.vue';
import Close from './icon/close.vue';
import Close2 from './icon/close2.vue';
import SelectDropdown from './select-dropdown.vue';

defineOptions({
	name: createName('select'),
});

const modelValue = defineModel<SelectProps['value']>('value');
const { options, maxTagCount, multiple, disabled, showSearch, filterOption } =
	defineProps(selectProps);
const emit = defineEmits<{
	change: [value: SelectProps['value']];
	select: [value: SelectProps['value'], item: SelectOptionsType];
	input: [value: SelectProps['value']];
	search: [value: SelectProps['value']];
	deselect: [value: SelectProps['value'], item: SelectOptionsType];
	'remove-tag': [value: SelectProps['value'], index: number];
	clear: [];
	'dropdown-visible-change': [selectDropdownShow: boolean];
	focus: [e: FocusEvent];
	blur: [e: FocusEvent];
}>();
const slots = defineSlots<{
	dropdownRender?: () => HTMLElement;
	suffixIcon?: () => HTMLElement;
}>();

const selectRef = useTemplateRef('select');
const selectInputRef = useTemplateRef('selectInput');
const selectDropdownRef = useTemplateRef('selectDropdown');
const selectDropdownShow = ref(false);

const label = ref();
const index = ref();
const searchValue = ref();
const select = ref([]);
const filterOptions = shallowRef(options);

const count = computed(() => {
	if (maxTagCount == 0) {
		return modelValue.value.length;
	} else {
		return maxTagCount
			? modelValue.value.length - ((maxTagCount ?? 0) <= 0 ? 0 : maxTagCount)
			: false;
	}
});
const maxCountSelect = computed(() =>
	select.value.slice(0, (maxTagCount ?? 0) >= 0 ? maxTagCount : undefined),
);

const selectItemClick = (item: SelectOptionsType) => {
	emit('select', item.value, toRaw(item));
	if (multiple) {
		const index = select.value.findIndex((v) => v.value === item.value);
		if (index === -1) select.value.push({ label: item.label, value: item.value });
		else {
			select.value.splice(index, 1);
			emit('deselect', item.value, toRaw(item));
		}
		modelValue.value = select.value.map((item) => item.value);
	} else {
		label.value = item.label ?? item.value;
		selectDropdownShow.value = false;
		if (modelValue.value === item.value) return;
		modelValue.value = item.value;
	}
};

const init = () => {
	if (!modelValue.value) {
		label.value = null;
		return;
	}
	if (Array.isArray(modelValue.value)) {
		let temp = new Set(modelValue.value);
		const indexMap = {};
		modelValue.value.forEach((value, index) => {
			indexMap[value] = index;
		});
		select.value = options
			.filter((item) => temp.has(item.value))
			.sort((a, b) => indexMap[a.value] - indexMap[b.value]);
	} else {
		const selecteOption = filterOptions.value.find((item) => item.value === modelValue.value);
		if (!selecteOption) return;
		label.value = selecteOption.title ?? selecteOption.label ?? selecteOption.value;
	}
};
onMounted(() => {
	init();
});

const scrollTo = () => {
	if (!selectDropdownShow.value || !filterOptions.value.length) return;
	const value = multiple ? modelValue.value[0] : modelValue.value;
	index.value = filterOptions.value.findIndex((item) => item.value === value) - 3;
	selectDropdownRef.value.scrollTo(index.value);
};
const selectClick = async () => {
	if (disabled) return;
	selectDropdownShow.value = !selectDropdownShow.value;
	if (showSearch) selectInputRef.value.focus();
	await nextTick();
	scrollTo();
};
const closeSelection = (index) => {
	if (disabled) return;
	emit('remove-tag', select.value[index].value, toRaw(select.value[index]));
	select.value.splice(index, 1);
	modelValue.value = select.value.map((item) => item.value);
};

watch(
	() => modelValue.value,
	() => {
		init();
	},
);
watch(
	() => options,
	() => {
		filterOptions.value = options;
	},
);
watch(
	() => selectDropdownShow.value,
	() => {
		if (selectDropdownShow.value) {
			filterOptions.value = options;
		} else {
			searchValue.value = null;
		}
		emit('dropdown-visible-change', selectDropdownShow.value);
	},
);

watch(
	() => modelValue.value,
	(value) => {
		emit('change', value);
	},
);

const handleInput = async (e: InputEvent) => {
	const inputValue = (e.target as HTMLInputElement).value;
	emit('input', inputValue);
	if (showSearch) {
		emit('search', inputValue);
	}
	if (!filterOption) {
		return;
	}
	filterOptions.value = options.filter((item) => {
		return filterOption(inputValue, item);
	});
	if (filterOptions.value.length == 0) return;
	await nextTick();
	selectDropdownRef.value.scrollTo(0);
};

const clear = () => {
	if (disabled) return;
	modelValue.value = multiple ? [] : '';
	emit('clear');
};

const showPlaceholder = computed(() =>
	showSearch && selectDropdownShow.value && searchValue.value ? 'hidden' : 'visible',
);
const showPlaceholder2 = computed(() =>
	!multiple ? !(label.value || modelValue.value) : !select.value.length,
);
const passwordIcon = computed(() =>
	showSearch && selectDropdownShow.value ? Search : (slots.suffixIcon ?? Arrow),
);
</script>

<template>
	<div
		:class="[
			'dd-select',
			size,
			{
				'dd-select-disabled': disabled,
				'dd-select-multiple': multiple,
				'dd-select-borderless': !bordered,
			},
		]"
		ref="select"
		:showSearch
		:clearable
		@click="selectClick"
	>
		<div :class="['dd-select-selector', { pl11: !select.length }]" :title="label ?? value">
			<span
				class="dd-select-selection-placeholder"
				v-if="showPlaceholder2"
				:style="{
					visibility: showPlaceholder,
				}"
			>
				{{ placeholder }}
			</span>
			<template v-if="!multiple">
				<span class="dd-select-selection-search">
					<input
						ref="selectInput"
						type="text"
						v-model="searchValue"
						v-bind="$attrs"
						class="dd-select-selection-search-input"
						:style="{ width: multiple ? '4px' : '100%' }"
						:readonly="!(showSearch && selectDropdownShow)"
						@input="handleInput"
						@focus="(e) => emit('focus', e)"
						@blur="(e) => emit('blur', e)"
					/>
					<!-- @blur="selectDropdownShow = false" -->
				</span>
				<span
					:class="['dd-select-selection-item', { 'dd-select-open': selectDropdownShow }]"
					:style="{
						visibility: searchValue && selectDropdownShow ? 'hidden' : 'visible',
					}"
					v-if="label || value"
				>
					{{ label ?? value }}
				</span>
			</template>
			<div class="dd-select-selection-overflow" v-else>
				<template v-if="select.length">
					<div
						class="dd-select-selection-overflow-item"
						v-for="(item, index) in maxCountSelect"
						:key="item.value"
					>
						<div class="dd-select-selection-item">
							<span class="dd-select-selection-item-content">{{ item.label }}</span>
							<span
								class="dd-select-selection-item-remove"
								v-if="!item.disabled"
								@click.stop="closeSelection(index)"
							>
								<Close />
							</span>
						</div>
					</div>
				</template>
				<template v-if="count && count >= 0">
					<div class="dd-select-selection-overflow-item">
						<div class="dd-select-selection-item">
							<span class="dd-select-selection-item-content">+ {{ count }} ...</span>
						</div>
					</div>
				</template>
				<div class="dd-select-selection-overflow-item dd-select-selection-overflow-input">
					<span
						class="dd-select-selection-search dd-select-selection-overflow-item-suffix"
					>
						<input
							ref="selectInput"
							type="text"
							v-model="searchValue"
							v-bind="$attrs"
							class="dd-select-selection-search-input"
							style="width: 100%"
							:readonly="!(showSearch && selectDropdownShow)"
							@input="handleInput"
							@focus="(e) => emit('focus', e)"
							@blur="(e) => emit('blur', e)"
						/>
					</span>
				</div>
			</div>
		</div>
		<div class="dd-select-arrow">
			<component class="dd-select-icon" :is="passwordIcon" />
			<Close2 class="dd-select-clear" @click.stop="clear" v-if="clearable && value" />
		</div>
		<Teleport to="body">
			<Popover
				v-if="selectRef"
				v-model:visible="selectDropdownShow"
				:instance="selectRef"
				:arrow="false"
				:autoWidth="false"
				:padding="4"
				:generate
				:popupClassName="size + ' ' + popupClassName"
				:width="popoverWidth"
				v-bind="$attrs"
				class="dd-select-popover"
			>
				<slot name="dropdownRender">
					<SelectDropdown
						v-if="filterOptions.length"
						:options="filterOptions"
						:value="multiple ? select : value"
						:multiple
						@selectItemClick="selectItemClick"
						ref="selectDropdown"
					/>
					<dd-empty v-else />
				</slot>
			</Popover>
		</Teleport>
	</div>
</template>

<style scoped>
@import './style/select.scss';
</style>
