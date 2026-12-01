<script lang="ts">
/**
 * 文章页的「编辑本文」入口
 *
 * 与面经页的 InterviewAdmin 保持同一套交互：默认 hidden，登录态校验通过后才放出来，
 * 未登录时连占位都没有。点击直达 /write/?edit=<仓库相对路径>，
 * 由内容管理同一套编辑器打开这篇，改完直接提交到仓库。
 */
import { onMount } from "svelte";

interface Props {
	/** 仓库相对路径，例如 src/content/posts/codex-install-failure.md */
	path: string;
	/** 按钮文案，默认「编辑本文」 */
	label?: string;
}

let { path, label = "编辑本文" }: Props = $props();

let authed = $state(false);

onMount(async () => {
	try {
		const res = await fetch("/api/auth/status/", {
			credentials: "same-origin",
		});
		if (!res.ok) return;
		const data = (await res.json()) as { authenticated?: boolean };
		authed = Boolean(data?.authenticated);
	} catch {
		authed = false;
	}
});

const href = $derived(`/write/?edit=${encodeURIComponent(path)}`);
</script>

{#if authed}
	<div class="pe-entry">
		<a {href} title={`在后台编辑：${path}`}>
			<svg
				class="pe-entry__icon"
				viewBox="0 0 24 24"
				fill="none"
				stroke="currentColor"
				stroke-width="1.9"
				stroke-linecap="round"
				stroke-linejoin="round"
				aria-hidden="true"
			>
				<path d="M11 5H6a2 2 0 0 0-2 2v11a2 2 0 0 0 2 2h11a2 2 0 0 0 2-2v-5" />
				<path d="M16.5 3.5a2.12 2.12 0 0 1 3 3L12 14l-4 1 1-4Z" />
			</svg>
			<span>{label}</span>
		</a>
	</div>
{/if}

<style>
	.pe-entry {
		display: flex;
		margin-bottom: 0.75rem;
	}

	.pe-entry a {
		display: inline-flex;
		align-items: center;
		gap: 0.35rem;
		padding: 0.32rem 0.7rem;
		border: 1px solid color-mix(in srgb, var(--primary) 45%, transparent);
		border-radius: 999px;
		background: color-mix(in srgb, var(--primary) 8%, transparent);
		font-size: 0.72rem;
		font-weight: 600;
		color: var(--primary);
		text-decoration: none;
		cursor: pointer;
		transition:
			background-color 0.2s ease,
			border-color 0.2s ease,
			color 0.2s ease;
	}

	.pe-entry a:hover {
		border-color: var(--primary);
		background: var(--primary);
		color: #fff;
	}

	.pe-entry__icon {
		width: 0.95rem;
		height: 0.95rem;
	}
</style>
