<template>
  <div class="min-h-screen bg-slate-950 text-slate-100">
    <NuxtRouteAnnouncer />
    <header class="border-b border-slate-800">
      <div class="mx-auto flex max-w-5xl items-center justify-between px-6 py-5">
        <div class="text-lg font-semibold tracking-wide">Citroen</div>
        <nav class="flex gap-4 text-sm text-slate-300">
          <a class="hover:text-white" href="/">Home</a>
        </nav>
      </div>
    </header>
    <main class="mx-auto max-w-5xl px-6 py-12">
      <NuxtPage />
    </main>
  </div>
</template>
