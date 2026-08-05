<script lang="ts">
  import {
    Trash as TrashIcon,
    ArrowRight as ArrowRightIcon,
  } from "@lucide/svelte";
  import type { NewPoll } from "../types";
  import type { SendingStatusUpdate } from "@webxdc/types";
  import { Switch } from "@skeletonlabs/skeleton-svelte";

  let question: string = $state("");
  let answers: string[] = $state(["", ""]);
  let allowMultipleVotes = $state(false);
  let allowChangingVotes = $state(false);
  let validQuestion: string = $derived(question.trim());
  let validAnswers: string[] = $derived(answers.filter((val) => val.trim()));
  let haveEnoughValidAnswers = $derived(validAnswers.length >= 2);
  let canRemoveAnswer: boolean = $derived(answers.length > 2);
  let lastIsFilled: boolean = $derived(answers[answers.length - 1].length > 0);

  function removeAnswer(index: number): void {
    answers.splice(index, 1);
  }

  function createPoll(): void {
    const payload: NewPoll = {
      type: "poll",
      question: validQuestion,
      answers: validAnswers,
      allowMultipleVotes: allowMultipleVotes,
      allowChangingVotes: allowChangingVotes,
      time: Date.now(),
    };

    const info = `${window.webxdc.selfName} created poll "${validQuestion}"`;
    const update: SendingStatusUpdate<NewPoll> = {
      payload: payload,
      info: info,
      document: validQuestion,
      notify: { "*": info },
    };

    window.webxdc.sendUpdate(update, "");
  }

  const requiredTrimmedPattern = `.*\\S.*`;
</script>

<form
  class="space-y-4"
  onsubmit={(e) => {
    e.preventDefault();
    createPoll();
  }}
>
  <h4 class="h4">New Poll</h4>
  <div>
    <label class="label">
      <span class="text-xs">Question</span>
      <input
        class="input"
        type="text"
        placeholder="Ask a question"
        bind:value={question}
        required
        pattern={requiredTrimmedPattern}
      />
    </label>
  </div>

  <section aria-labelledby="answer-section-header" class="space-y-1">
    <h5 id="answer-section-header" class="text-xs">Answer</h5>
    {#each { length: answers.length + (lastIsFilled ? 1 : 0) }, i}
      {@const isExtraItem = i >= answers.length}
      <div class="flex space-x-1">
        <!-- If don't have enough valid answers,
        make sure to show validation error.
        Not all answers have to be filled, just 2 is enough. -->
        <!-- `i` could be out of range, `bind:value={answers[i]}`
        doesn't break because of this. -->
        <input
          class="input"
          type="text"
          placeholder="Option"
          bind:value={answers[i]}
          required={!haveEnoughValidAnswers ? true : false}
          pattern={!haveEnoughValidAnswers ? requiredTrimmedPattern : undefined}
        />
        <button
          type="button"
          class="btn-icon preset-outlined-surface-500"
          title="Remove answer"
          aria-label="Remove answer"
          disabled={!canRemoveAnswer || isExtraItem}
          onclick={() => removeAnswer(i)}
        >
          <TrashIcon />
        </button>
      </div>
    {/each}
  </section>

  <section aria-labelledby="settings-section-header" class="space-y-1.5">
    <h5 id="settings-section-header" class="text-xs">Settings</h5>
    <div>
      <label class="flex justify-between select-none">
        Allow multiple votes
        <Switch
          checked={allowMultipleVotes}
          onCheckedChange={(e) => (allowMultipleVotes = e.checked)}
          stateFocused="outline-2 outline-offset-2"
        />
      </label>
    </div>
    <div>
      <label class="flex justify-between select-none">
        Allow changing votes
        <Switch
          checked={allowChangingVotes}
          onCheckedChange={(e) => (allowChangingVotes = e.checked)}
          stateFocused="outline-2 outline-offset-2"
        />
      </label>
    </div>
  </section>

  <div>
    <button type="submit" class="btn preset-filled-primary-500">
      Create
      <ArrowRightIcon />
    </button>
  </div>
</form>
