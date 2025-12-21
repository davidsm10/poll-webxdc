<script lang="ts">
  import {
    Trash as TrashIcon,
    Plus as PlusIcon,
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

  function addAnswer(): void {
    answers.push("");
  }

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
    {#each answers, i}
      <div class="flex space-x-1">
        <!-- If don't have enough valid answers,
        make sure to show validation error.
        Not all answers have to be filled, just 2 is enough. -->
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
          disabled={!canRemoveAnswer}
          onclick={() => removeAnswer(i)}
        >
          <TrashIcon />
        </button>
      </div>
    {/each}
    <div>
      <button
        type="button"
        class="btn preset-outlined-surface-500"
        onclick={addAnswer}
      >
        <PlusIcon />
        Add answer
      </button>
    </div>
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
