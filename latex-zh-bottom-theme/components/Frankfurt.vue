<template>
	<footer class="absolute left-0 right-0 z-50 flex items-center text-sm px-4 -mx-4"
		:class="($slidev.configs.infoLine ?? true) ? 'bottom-8' : 'bottom-0'"
		style="background:black">
		<div v-for="(sec, i) in sections" class="flex-1 py-1 px-3"
			 :class="sec[1].includes($slidev.nav.currentPage - 1) ? 'text-white' : 'text-stone'" :key="i">
			<div>{{ sec[0] || "&emsp;" }}</div>
			<div>
				<span v-for="p in sec[1]" :key="p">
					<Link :to="p + 1" style="color:unset">{{ $slidev.nav.currentPage == p + 1 ? "●" : "○" }}</Link>
				</span>
			</div>
		</div>
		<img
			src="../assets/logo.png"
			class="flex-none mx-3 select-none"
			style="height: 2rem; width: auto; filter: brightness(0) invert(1);"
		/>
	</footer>
</template>

<script setup lang="ts">
	import { computed } from "vue";
	import Link from "@slidev/client/builtin/Link.vue";

	import type { SlideInfoBase } from "@slidev/types";

	const sections = computed(() => {
		const result: [string, number[]][] = [];
		let pages: number[] = [];
		let title = "";
		for(let i = 1; i < $slidev.nav.slides.length; i++) {
			const slide = $slidev.nav.slides[i];
			const section = (slide.meta?.slide as SlideInfoBase)?.frontmatter?.section;
			if(section && section != title) {
				if(pages.length > 0) result.push([title, pages]);
				pages = [];
				title = section;
			}
			pages.push(i);
		}
		result.push([title, pages]);
		return result;
	});
</script>
