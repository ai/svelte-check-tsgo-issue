<script lang="ts">
  import type { MouseEventHandler } from 'svelte/elements'

  let {
    href,
    name,
    onclick
  }: {
    href?: string
    name: string
    onclick?: MouseEventHandler<HTMLAnchorElement | HTMLButtonElement>
  } = $props()
</script>

<a {href} {onclick}>
  {name}
</a>
