---
name: rule-web-ui
description: Apply or assess Vue and TypeScript UI, navigation, localization, reading progress and saved browser state in OtakuRoom Web.
---

# Web UI

## Keep the view tied to the current visit

Use Vue 3 single-file components with `<script setup lang="ts">` and the project's strict TypeScript settings. Keep rendering and gestures in the component. Reuse the feature's typed state and operations for decisions shared across views. Validate external and stored values before treating them as typed state.

Cancel obsolete work and release listeners and object URLs when their owner changes or unmounts. Check the current visit, account and source before applying asynchronous results. A late gallery response must neither restore withdrawn rows nor move the reader's focus away from an active selection.

Use [localized labels](../../../src/locales/index.ts) in simplified Chinese, traditional Chinese, English and Japanese order. Keep actions, errors and charge notices equivalent across languages and usable with touch and keyboard on narrow and wide layouts.

## Distinguish location, reading and progress

Keep direct loads, shared links and [routes](../../../src/app/routes.ts) consistent. A scene query locates a card. A scene path opens the reader. Neither authorizes a purchase. Preserve browser visit order and each section's logical Back target through [navigation](../../../src/app/navigation.ts). Restore focus and scroll only while the visitor has not taken control.

Keep history, watchlists, user-added subscriptions, saved filter presets and reading progress in the current verified account's browser-local scope. Public catalogs, built-in and published preset definitions and device preferences such as theme, language, rail collapse and grid density remain shared. Keep all existing access restrictions.

On account change, immediately retire the previous personal view, clear parked views and filters, and discard stale personal-view results. Restore only the settled current scope's records, including when returning to an account. A settled signed-out state has its own anonymous scope; pending or uncertain identity must not use it. Keep legacy unscoped records intact and outside active scopes; do not migrate or claim them automatically. Do not add cross-device synchronization.

Recheck saved targets against the permitted catalog. When Web Locks are available, reread and check the latest history or watchlist state inside the write lock before replacing it. Without that API, these lists use an unlocked fallback that cannot guarantee cross-tab serialization. Account mutations still require their lock.

Advance account-scoped progress only from visible content in the matching visit and edition. Preserve normal progress during a filtered scene review. Restore video paused. A saved location cannot resume automatic purchases.
