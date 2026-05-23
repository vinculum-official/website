<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/logo.png';

	let { children } = $props();
</script>

<svelte:head><link rel="icon" href={favicon} />
<title>this is vinculum</title></svelte:head>
{@render children()}
