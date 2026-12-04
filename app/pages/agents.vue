<script setup lang="ts">
definePageMeta({ heroBackground: false })

useSeoMeta({
  title: 'Nuxt for AI Agents',
  description: 'Coding agents build Nuxt apps with fewer tokens and clear errors to fix, and the apps they ship work for the agents your users bring.'
})
</script>

<template>
  <div class="seam-tokens">
    <AgentsLabH4Hero />

    <UContainer>
      <section class="pt-24 lg:pt-32">
        <p class="max-w-[24ch] font-heading text-[28px]/[1.15] font-medium tracking-[-0.025em] text-balance text-highlighted sm:text-[36px]/[1.12]">
          We didn't create Nuxt for agents.
          <span class="text-dimmed">The conventions we made for people happen to suit them, in both directions.</span>
        </p>
      </section>

      <AgentsLabH4Heading
        id="development"
        index="01"
        title="While your agent builds."
        sub="Conventions tell it where things go, and the dev server tells it what broke."
      />

      <div class="flex flex-col gap-16 lg:gap-20">
        <AgentsLabH4Frame
          title="A loop the agent can read"
          class="!border-t-0"
          description="It writes a file, the file name becomes the route, and the dev server reports types and problems in a form it can act on."
          stage="lg:h-[330px]"
        >
          <LazyAgentsLabH4SceneLoop hydrate-on-visible />
        </AgentsLabH4Frame>

        <div class="grid gap-16 lg:grid-cols-2 lg:gap-x-16 lg:gap-y-16">
          <AgentsLabH4Frame
            title="Right on the first try"
            description="320 of 352 runs across 11 models and 32 Nuxt tasks, each in a fresh sandbox with hidden checks."
            to="/evals"
            link="See the evals"
            stage="h-[330px] sm:h-[300px]"
          >
            <LazyAgentsLabH4SceneEvals hydrate-on-visible />
          </AgentsLabH4Frame>

          <AgentsLabH4Frame
            title="Typecheck in 0.6 s"
            description="3,000 typed routes, down from 53 s. Maintainer benchmark for typed $fetch, opt-in since Nuxt 4.6."
            stage="h-[270px] sm:h-[300px]"
          >
            <LazyAgentsLabH4SceneTypecheck hydrate-on-visible />
          </AgentsLabH4Frame>
        </div>

        <div class="grid gap-16 lg:grid-cols-2 lg:gap-x-16 lg:gap-y-16">
          <AgentsLabH4Frame
            title="Errors an agent can fix"
            description="Stable codes with a why and a fix, source-mapped server errors, and runtime config checked against your schema."
            to="/docs/errors/e1001"
            link="See NUXT_E1001"
            stage="h-[290px]"
          >
            <LazyAgentsLabH4SceneErrors hydrate-on-visible />
          </AgentsLabH4Frame>

          <AgentsLabH4Frame
            id="connect-your-agent"
            title="Connect your agent"
            description="13 tools for docs, modules, deploy guides and release notes."
            stage="h-[290px]"
            class="scroll-mt-24"
          >
            <LazyAgentsLabH4SceneConnect hydrate-on-visible />
            <template #footer>
              <UInputCopy
                value="https://nuxt.com/mcp"
                label="https://nuxt.com/mcp"
                class="mt-4 w-full max-w-[360px]"
              />
            </template>
          </AgentsLabH4Frame>
        </div>
      </div>
    </UContainer>

    <div class="mt-20 lg:mt-28">
      <LazyAgentsLabH4Interlude hydrate-on-visible />
    </div>

    <UContainer>
      <AgentsLabH4Heading
        id="production"
        index="02"
        title="After you ship."
        sub="The app works for the agents your users bring."
      />

      <div class="flex flex-col gap-16 lg:gap-20">
        <LazyAgentsLabH4Strip hydrate-on-visible />

        <AgentsLabH4Frame
          title="WebMCP built in"
          stage=""
          to="/docs/guide/ai/webmcp"
          link="WebMCP docs"
          copy="side"
        >
          <template #description>
            Experimental, since Nuxt 4.7. Tag a function with <code class="font-mono text-[0.9em] text-highlighted">@tool</code> and an agent in the browser can call it wherever a user could click it.
          </template>
          <LazyAgentsLabH4SceneWebmcp hydrate-on-visible />
        </AgentsLabH4Frame>

        <div class="grid gap-16 lg:grid-cols-2 lg:gap-x-16 lg:gap-y-16">
          <AgentsLabH4Frame
            title="Your own MCP server"
            description="Each file in server/mcp/ is a tool. The tools at nuxt.com/mcp are built with @nuxtjs/mcp-toolkit."
            to="/modules/mcp"
            link="See the module"
            stage="h-[440px] sm:h-[290px]"
          >
            <LazyAgentsLabH4SceneMcp hydrate-on-visible />
          </AgentsLabH4Frame>

          <AgentsLabH4Frame
            title="Markdown for every page"
            description="Agents that send Accept: text/markdown, or add .md to a docs URL, get Markdown instead of HTML. For the data fetching page, that's 34 KB instead of 824 KB."
            stage="h-[290px]"
          >
            <LazyAgentsLabH4SceneMarkdown hydrate-on-visible />
          </AgentsLabH4Frame>
        </div>

        <AgentsLabH4Frame
          title="Fast for the people using it"
          description="Second of ten on interaction in the e18e framework benchmark, server-rendered and client-rendered."
          to="https://frameworks.e18e.dev/run-time/"
          link="See the full results"
          stage="h-[370px] sm:h-[230px]"
        >
          <LazyAgentsLabH4SceneSpeed hydrate-on-visible />
        </AgentsLabH4Frame>
      </div>

      <AgentsLabH4Heading
        id="build-ai"
        index="03"
        title="Build AI features."
        sub="A template, chat components and an assistant to start from."
      />
      <LazyAgentsLabH4BuildAi bare hydrate-on-visible />

      <aside class="mt-20 border-t border-(--hair) py-10 lg:mt-28">
        <p class="max-w-[72ch] text-[13px]/[1.6] text-muted">
          <span class="font-medium text-default">Also measured elsewhere.</span>
          In
          <a
            href="https://nolanlawson.com/2026/10/28/the-ai-cost-of-javascript-frameworks/"
            target="_blank"
            rel="noopener"
            class="font-medium text-highlighted transition-colors hover:text-primary"
          >Nolan Lawson's benchmark ↗</a>,
          Claude Code built the same small app five times in each of 12 frameworks, and Nuxt used the fewest tokens (a median of 3.85M). One app and one model, so read it as a signal, not a ranking.
        </p>
      </aside>
    </UContainer>
  </div>
</template>

<style scoped>
.seam-tokens {
  --seam-surface: #ffffff;
  --seam-line: #e4e4e7;
  --seam-ink-1: #18181b;
  --seam-ink-2: #52525b;
  --seam-ink-3: #d4d4d8;
  --seam-on-primary: #0a0a0a;
  --seam-accent: #16a34a;
  --seam-img-1: #f4f4f5;
  --seam-img-2: #e4e4e7;
  --seam-shape: #ffffff;
  --seam-read: rgb(244 244 245 / 0.72);
  --seam-dot: rgb(161 161 170 / 0.35);
  --f-noise: #9aa2ae;
  --f-dot: #d3d8de;
  --f-dim: #6b7280;
  --f-ink: #111418;
  --f-pri: #00a862;
  --f-noise-k: 0.38;
  --hair: color-mix(in oklab, var(--ui-border) 70%, transparent);
  overflow-x: clip;
}

.dark .seam-tokens {
  --seam-surface: #121214;
  --seam-line: #26262b;
  --seam-ink-1: #fafafa;
  --seam-ink-2: #a1a1aa;
  --seam-ink-3: #3f3f46;
  --seam-on-primary: #0a0a0a;
  --seam-accent: var(--ui-primary);
  --seam-img-1: #1c1c20;
  --seam-img-2: #27272a;
  --seam-shape: #3f3f46;
  --seam-read: rgb(9 9 11 / 0.5);
  --seam-dot: rgb(82 82 91 / 0.5);
  --f-noise: #6b7380;
  --f-dot: #2b3038;
  --f-dim: #7a838f;
  --f-ink: #e8ebef;
  --f-pri: #00dc82;
  --f-noise-k: 0.25;
  --hair: color-mix(in oklab, var(--ui-border) 75%, transparent);
}
</style>

<style>
/* Depth for every card on the page: a soft contact shadow in light mode,
   a 1px top highlight and a deep falloff in dark mode. */
.h4-card {
  box-shadow: 0 1px 2px rgb(0 0 0 / 0.04), 0 12px 32px -18px rgb(0 0 0 / 0.22);
}

.dark .h4-card {
  box-shadow: inset 0 1px 0 rgb(255 255 255 / 0.045), 0 24px 48px -24px rgb(0 0 0 / 0.9);
  background-image: linear-gradient(to bottom, rgb(255 255 255 / 0.018), transparent 160px);
}
</style>
