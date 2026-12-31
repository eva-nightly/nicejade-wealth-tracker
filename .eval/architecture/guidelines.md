# Guidelines

Conventions backed by **≥2** real, verbatim code examples. Anything with fewer is omitted below.

## Represent domain concepts and public data shapes with explicit TypeScript types or interfaces.

- `client/src/helper/aiContext.ts`:

  ```
  export interface ChatMessage {
  ```

- `client/src/helper/aiContext.ts`:

  ```
  interface AssetItem {
  ```

- `client/src/helper/report.ts`:

  ```
  export type PeriodType = 'month' | 'year'
  ```

- `client/src/helper/report.ts`:

  ```
  export interface PeriodAnchors {
  ```

## Keep client API request construction reusable, with shared request or path helpers and focused endpoint wrappers.

- `client/src/helper/ajax.ts`:

  ```
  const queryString = (url, query) => {
  ```

- `client/src/helper/ajax.ts`:

  ```
  const requestHandle = (params) => {
  ```

- `client/src/helper/apis.ts`:

  ```
  const genApiPath = (path) => {
  ```

- `client/src/helper/apis.ts`:

  ```
  export const createAssets = (data) => {
  ```

## Use asynchronous functions for initialization and remote settings-loading workflows.

- `client/src/helper/auth.ts`:

  ```
  export const initializeAuth = async () => {
  ```

- `client/src/helper/settings.ts`:

  ```
  export const loadUserSettings = async (): Promise<any> => {
  ```

- `client/src/helper/settings.ts`:

  ```
  const response: any = await getUserSettings()
  ```

## Expose routing structures and router capabilities through explicit module exports.

- `client/.routify/instance.default.js`:

  ```
  export const router = createRouter({routes})
  ```

- `client/.routify/instance.default.js`:

  ```
  export { Router, routes }
  ```

- `client/.routify/route-map.js`:

  ```
  export const map = {
  ```

- `client/.routify/routes.default.js`:

  ```
  export default {
  ```

## Allow standalone CLI configuration to be overridden through environment variables while retaining defaults.

- `.github/scripts/generate-star-history.mjs`:

  ```
  const OWNER = process.env.STAR_HISTORY_OWNER || 'nicejade'
  ```

- `.github/scripts/generate-star-history.mjs`:

  ```
  const REPO = process.env.STAR_HISTORY_REPO || 'wealth-tracker'
  ```
