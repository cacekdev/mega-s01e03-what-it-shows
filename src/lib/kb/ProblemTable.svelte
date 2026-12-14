<script lang="ts">
  import reports from '#lib/data/reports-4471.json';
  import notes from '#lib/data/desk-notes.json';
  import tickets from '#lib/data/tickets-4471.json';
  import { problemsIn } from '#lib/kb/problems';
  import { tenantOf } from '#lib/kb/locales';
  import type { Report } from '#lib/kb/causes';

  let { ticket }: { ticket: number } = $props();

  const NAME: Record<string, string> = {
    parser: 'shared parser reads dates month first',
    hint: 'booking-v3 form hints MM/DD/YYYY to day-first tenants',
    shift: 'date moves by one day',
    unplaced: 'no tenant on file',
  };
  const filed = tickets as Record<string, { number: number; url: string; resolution?: string; note?: string }>;
  const groups = $derived(problemsIn(reports as Report[], ticket, tenantOf, notes.oneDayMove));
  const total = $derived(new Set(groups.flatMap((g) => g.reports.map((r) => r.id))).size);
  const shifted = $derived(groups.find((g) => g.problem === 'shift')?.reports.length ?? 0);
  const list = (o: Record<string, number>) =>
    Object.entries(o)
      .sort((a, b) => b[1] - a[1])
      .map(([k, n]) => `${k} ×${n}`)
      .join(' · ');
</script>

<p class="sum">
  <strong>{total}</strong> unique reports in #{ticket} · <strong>{groups.length}</strong>
  {groups.length === 1 ? 'problem' : 'problems'}
</p>

<table>
  <thead>
    <tr><th>problem</th><th>reports</th><th>tenants</th><th>came in by</th><th>intake tagged</th><th>seen</th><th>ticket</th></tr>
  </thead>
  <tbody>
    {#each groups as g (g.problem)}
      <tr>
        <td><code>{g.problem}</code><br /><span class="muted">{NAME[g.problem]}</span></td>
        <td><strong>{g.reports.length}</strong></td>
        <td>{g.tenants.length}</td>
        <td class="muted">{list(g.channels)}</td>
        <td class="muted">{list(g.taggedAs)}</td>
        <td class="muted">{g.firstSeen} → {g.lastSeen}</td>
        <td>
          {#if filed[g.problem]}<a href={filed[g.problem].url}>#{filed[g.problem].number}</a>{#if filed[g.problem].resolution}<br /><span class:warn={filed[g.problem].resolution === 'open'} class="muted">{filed[g.problem].resolution}</span>{/if}{:else}<span class="warn">none yet</span>{/if}
        </td>
      </tr>
    {/each}
  </tbody>
</table>

{#if shifted}
  <p class="muted">The {shifted} one-day moves are counted twice: under the cause the desk files them by tenant, and under <code>shift</code>, the problem they show.</p>
{/if}

<details>
  <summary>tenants per problem</summary>
  <ul>
    {#each groups as g (g.problem)}
      <li><code>{g.problem}</code>: {g.tenants.join(', ')}</li>
    {/each}
  </ul>
</details>

<style>
  .sum { font-size: 1.1rem; }
  .muted { color: var(--muted); font-size: 0.85em; }
  .warn { color: var(--warn); font-weight: 600; }
</style>
