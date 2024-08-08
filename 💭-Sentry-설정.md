## Sentry 접속 사이트

[Sentry](https://2024-coduo.sentry.io/issues/?project=4507723281268736)

## Sentry 설정 방법

```bash
yarn add @sentry/react
```

```bash
npx @sentry/wizard@latest -i sourcemaps
```

- 위 명령어를 실행하면 기본적인 센트리 설정을 도와준다.
- 우리 프로젝트의 경우에는 하나의 env 안에 Sentry 관련 민감 정보도 같이 보관했다.

## Env
.env.production

```jsx
...
SENTRY_AUTH_TOKEN=""
SENTRY_DSN=""
```

- 개발 환경과 배포 환경에서의 `env` 를 나눠서 사용할 수 있도록 분리하였다.
    - `.env.development`
    - `.env.production`

## 초기 설정

```tsx
Sentry.init({
  dsn: process.env.SENTRY_DSN,
  integrations: [Sentry.browserTracingIntegration(), Sentry.replayIntegration()],

  tracesSampleRate: 1.0,
  
  tracePropagationTargets: [/^https:\/\/coduo\.site\/api/],
  
  replaysSessionSampleRate: 0.1,
  
  replaysOnErrorSampleRate: 1.0,

});

```

## 소스맵 설정

```js
devtool: 'source-map',
```

- `production` 환경에서 위와 같은 설정을 `webpack.production.config.js` 에 추가하였다.

```js
sentryWebpackPlugin({
  authToken: process.env.SENTRY_AUTH_TOKEN,
  org: '',
  project: '',
  telemetry: false,
  sourcemaps: {
    assets: './dist/**',
    filesToDeleteAfterUpload: './dist/**/*.map',
  },
}),
```

- 소스맵이 그대로 노출되는 상황을 방지하기 위해 위와 같은 설정을 `webpack.production.config.js` 에 추가하였다.

## 환경 분리

```json
"start": "webpack serve --config=webpack.development.config.js",
"build": "webpack --config=webpack.production.config.js",
"prod": "webpack serve --port 3001 --config=webpack.production.config.js",
```

- `webpack.merge` 를 사용하여 공통 웹팩과 개발 환경, 배포 환경의 웹팩 설정 파일을 분리하였다.
    - `webpack.common.config.js`
    - `webpack.develop.config.js`
    - `webpack.production.config.js`

## 에러 핸들링

### **process is not defined**

- env path를 따로 설정하여 해결하였다.

```jsx
const env = dotenv.config({ path: '.env.development' }).parsed;

const envKeys = env
  ? Object.keys(env).reduce((prev, next) => {
      prev[`process.env.${next}`] = JSON.stringify(env[next]);
      return prev;
    }, {})
  : {};
```

```jsx
const env = dotenv.config({ path: '.env.production' }).parsed;

const envKeys = env
  ? Object.keys(env).reduce((prev, next) => {
      prev[`process.env.${next}`] = JSON.stringify(env[next]);
      return prev;
    }, {})
  : {};
```

### **네트워크 API 요청 시 로그 찍히지 않는 오류**

- `fetcher` 에서 에러 처리 할 때 Sentry에서 제공하는 옵션을 사용해서 에러를 잡아주어야 한다.

```jsx
import * as Sentry from '@sentry/react';
///
catch(error){
	Sentry.captureException(error);✅
	throw new Error(error.message)
}
```