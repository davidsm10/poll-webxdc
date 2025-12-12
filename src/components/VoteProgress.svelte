<script lang="ts">
  let {
    answer,
    votes,
    totalVotes,
  }: { answer: string; votes: number; totalVotes: number } = $props();
  let percent = $derived((votes / totalVotes) * 100 || 0);
</script>

<div>
  <div class="flex justify-between items-baseline-last">
    <div>{answer}</div>
    <div class="text-xs">{`${percent.toFixed(0)}% (${votes} votes)`}</div>
  </div>
  <div>
    <!-- The same info is already provided above,
    so this can be `aria-hidden`. -->
    <progress aria-hidden="true" class="progress" max="100" value={percent}
    ></progress>
  </div>
</div>
