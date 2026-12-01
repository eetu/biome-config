<script lang="ts">
  import { onMount } from "svelte";

  let { name }: { name: string } = $props();
</script>

<p>{name}</p>
