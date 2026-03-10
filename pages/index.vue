<template>
  <section class="space-y-6">
    <div class="rounded-2xl border border-slate-800 bg-slate-900/60 p-8">
      <p class="text-sm uppercase tracking-[0.3em] text-slate-400">Frontend</p>
      <h1 class="mt-4 text-3xl font-semibold">Nuxt 3 + Tailwind + Pinia</h1>
      <p class="mt-3 text-slate-300">
        This frontend is ready for UI work. Start building pages in
        <code class="rounded bg-slate-800 px-2 py-1">pages</code> and shared UI in
        <code class="rounded bg-slate-800 px-2 py-1">components</code>.
      </p>
    </div>
    <div class="grid gap-4 md:grid-cols-2">
      <div class="rounded-2xl border border-slate-800 bg-slate-900/40 p-6">
        <h2 class="text-lg font-semibold">Pinia Store</h2>
        <p class="mt-2 text-sm text-slate-300">
          Register new stores in <code class="rounded bg-slate-800 px-1">stores</code>.
        </p>
      </div>
      <div class="rounded-2xl border border-slate-800 bg-slate-900/40 p-6">
        <h2 class="text-lg font-semibold">Tailwind</h2>
        <p class="mt-2 text-sm text-slate-300">
          Customize in <code class="rounded bg-slate-800 px-1">tailwind.config.ts</code>.
        </p>
      </div>
    </div>
  </section>
</template>
