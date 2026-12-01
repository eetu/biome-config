<script lang="ts">
  let { label, hint }: { label: string; hint?: string } = $props();
  let open = $state(false);
</script>

<label class="row">
  {label}
  <input type="checkbox" bind:checked={open} />
</label>
{#if open && hint}
  <p class="hint">{hint}</p>
{/if}

<style>
  .row {
    display: flex;
    gap: 4px;
  }
</style>
