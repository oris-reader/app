<script lang="ts">
  const targets = [
    {
      name: 'Desktop',
      description: 'Run the shared shell with native packaging for macOS, Windows, and Linux.',
      commands: ['npm run tauri:dev', 'npm run tauri:build'],
    },
    {
      name: 'iOS',
      description: 'Generate the Xcode wrapper and iterate on the same Svelte UI inside a Tauri mobile container.',
      commands: ['npm run tauri:ios:init', 'npm run tauri:ios:dev', 'npm run tauri:ios:build'],
    },
    {
      name: 'Android',
      description: 'Generate the Android Studio project and run the same app with Tauri mobile bindings.',
      commands: [
        'npm run tauri:android:init',
        'npm run tauri:android:dev',
        'npm run tauri:android:build'
      ],
    },
  ]

  const setupSteps = [
    'Use your mise-managed Node runtime to install dependencies with npm install.',
    'Run npm run tauri:dev for desktop development.',
    'Initialize mobile wrappers with npm run tauri:ios:init and npm run tauri:android:init once Xcode and Android SDK tooling are ready.',
  ]
</script>

<svelte:head>
  <title>App</title>
  <meta
    name="description"
    content="A Tauri + Svelte starter configured for desktop, iOS, and Android targets."
  />
</svelte:head>

<main class="shell">
  <section class="hero">
    <p class="eyebrow">Tauri + Svelte</p>
    <h1>One codebase, ready for desktop, iOS, and Android.</h1>
    <p class="lead">
      This workspace is set up as a Tauri v2 app with a Svelte frontend, mobile-friendly Vite
      dev settings, and local commands for all three target families.
    </p>
    <div class="cta-row">
      <a class="primary" href="https://v2.tauri.app/start/" target="_blank" rel="noreferrer">
        Tauri docs
      </a>
      <a class="secondary" href="https://svelte.dev/docs/svelte/overview" target="_blank" rel="noreferrer">
        Svelte docs
      </a>
    </div>
  </section>

  <section class="grid" aria-label="Project targets">
    {#each targets as target}
      <article class="card">
        <div class="card-header">
          <p class="label">{target.name}</p>
          <span class="status">Configured</span>
        </div>
        <p class="card-copy">{target.description}</p>
        <div class="command-list">
          {#each target.commands as command}
            <code>{command}</code>
          {/each}
        </div>
      </article>
    {/each}
  </section>

  <section class="details">
    <article class="panel">
      <p class="label">Workspace notes</p>
      <h2>What is already wired in</h2>
      <ul>
        <li>Tauri lives in <code>src-tauri</code> with a mobile-ready Rust library entry point.</li>
        <li>Vite is pinned to versions that work with Node <code>22.0.0</code>.</li>
        <li>The dev server listens on port <code>1420</code> and supports Tauri mobile host forwarding.</li>
      </ul>
    </article>

    <article class="panel">
      <p class="label">Next steps</p>
      <h2>Finish the platform setup</h2>
      <ol>
        {#each setupSteps as step}
          <li>{step}</li>
        {/each}
      </ol>
    </article>
  </section>
</main>
