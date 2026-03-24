<script lang="ts">
  import NavbarButton from '../navbar/button.svelte'
</script>

<NavbarButton
  wrongProp="should generate error"
  onclick={e => {
    e.preventDefault()
  }}
  size="icon"
/>
