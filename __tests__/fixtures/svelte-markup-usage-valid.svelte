<script lang="ts">
  import { writable } from "svelte/store";
  import Badge from "./Badge.svelte";

  let { items }: { items: string[] } = $props();
  const count = writable(0);
  let active = $state(false);
  let color = $state("red");
  let value = $state("");
  const shout = (s: string) => s.toUpperCase();
</script>

<div class:active style:color>
  <input bind:value />
  {#each items as item (item)}
    <Badge />
    <span>{shout(item)} {$count}</span>
  {/each}
</div>
