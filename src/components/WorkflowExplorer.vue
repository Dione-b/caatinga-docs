<script setup lang="ts">
import { ref } from "vue";

interface Stage {
  id: string;
  name: string;
  command: string;
  purpose: string;
  input: string;
  output: string;
}

const stages: Stage[] = [
  {
    id: "init",
    name: "init",
    command: "npx ctg init my-dapp",
    purpose: "Scaffold a project: a counter contract, a React app wired to it, and the two Caatinga files.",
    input: "A project name. Add --minimal for contracts only, no frontend.",
    output: "my-dapp/ with caatinga.config.ts, caatinga.artifacts.json and contracts/",
  },
  {
    id: "build",
    name: "build",
    command: "npx ctg build",
    purpose: "Compile every configured Rust contract to Soroban WASM. Pass a name to build one.",
    input: "contracts/ and the wasm path of each contract in caatinga.config.ts",
    output: "A .wasm file at each configured wasm path",
  },
  {
    id: "deploy",
    name: "deploy",
    command: "npx ctg deploy --network testnet --source alice",
    purpose: "Deploy in dependency order. Contracts already on the network are skipped.",
    input: "The built WASM, the network config and a Stellar CLI identity alias",
    output: "Contract IDs and WASM hashes in caatinga.artifacts.json",
  },
  {
    id: "generate",
    name: "generate",
    command: "npx ctg generate --network testnet",
    purpose: "Generate TypeScript bindings for what is deployed. deploy also does this for you.",
    input: "caatinga.artifacts.json and frontend.bindingsOutput",
    output: "One typed client per contract in src/contracts/generated/",
  },
  {
    id: "invoke",
    name: "invoke",
    command: "npx ctg invoke counter.increment --source alice",
    purpose: "Sign and submit a call that changes contract state.",
    input: "contract.method, a signing alias, and arguments after --",
    output: "The submitted transaction and the method's return value",
  },
  {
    id: "read",
    name: "read",
    command: "npx ctg read counter.get",
    purpose: "Simulate a call and print the result. Nothing is signed or submitted.",
    input: "contract.method, and arguments after --",
    output: "The decoded return value, optionally checked with --expect",
  },
];

const activeStage = ref<Stage>(stages[0]);
const copied = ref(false);

function selectStage(stage: Stage) {
  activeStage.value = stage;
  copied.value = false;
}

function copyCommand() {
  navigator.clipboard.writeText(activeStage.value.command);
  copied.value = true;
  setTimeout(() => {
    copied.value = false;
  }, 2000);
}
</script>

<template>
  <div class="w-full border border-border bg-surface">
    <ol class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-6 border-b border-border" aria-label="Stages">
      <li v-for="(stage, idx) in stages" :key="stage.id" class="flex">
        <button
          type="button"
          @click="selectStage(stage)"
          :aria-pressed="activeStage.id === stage.id"
          :class="[
            'flex w-full items-baseline gap-2 border-b-2 px-4 py-3 text-left font-mono text-sm transition-colors cursor-pointer focus-visible:outline-2 focus-visible:-outline-offset-2 focus-visible:outline-primary',
            activeStage.id === stage.id
              ? 'border-primary text-ink'
              : 'border-transparent text-muted hover:text-ink',
          ]"
        >
          <span class="text-xs text-muted">{{ idx + 1 }}</span>
          <span>{{ stage.name }}</span>
        </button>
      </li>
    </ol>

    <div class="flex flex-col gap-6 p-4 sm:p-6">
      <div class="flex items-center justify-between gap-3 border border-border bg-bg px-4 py-3 min-w-0">
        <code class="font-mono text-sm text-ink overflow-x-auto whitespace-nowrap">{{ activeStage.command }}</code>
        <button
          type="button"
          @click="copyCommand"
          class="shrink-0 text-sm text-muted hover:text-ink transition-colors cursor-pointer focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-primary"
        >
          {{ copied ? "Copied" : "Copy" }}
        </button>
      </div>

      <p class="max-w-[60ch] text-base leading-relaxed text-ink">{{ activeStage.purpose }}</p>

      <dl class="grid grid-cols-1 gap-4 md:grid-cols-2">
        <div class="flex flex-col gap-1 border-t border-border pt-3">
          <dt class="text-sm font-semibold text-ink">Needs</dt>
          <dd class="text-sm leading-relaxed text-muted">{{ activeStage.input }}</dd>
        </div>
        <div class="flex flex-col gap-1 border-t border-border pt-3">
          <dt class="text-sm font-semibold text-ink">Produces</dt>
          <dd class="text-sm leading-relaxed text-muted">{{ activeStage.output }}</dd>
        </div>
      </dl>
    </div>
  </div>
</template>
