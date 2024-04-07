## Cors 우회

개발환경에서 생산성을 높이기 위해 Cors를 우회하는 Proxy를 설정했습니다.

```js
import { defineConfig } from "vite";
import tsConfigPaths from "vite-tsconfig-paths";

import react from "@vitejs/plugin-react-swc";

// https://vitejs.dev/config/
export default defineConfig({
  plugins: [react(), tsConfigPaths()],
  server: {
    proxy: {
      "/api": {
        target: baseUrl, // 사용할 요청 도메인을 설정한다. 처음에는 하드코딩했습니다.
        changeOrigin: true, // HTTP 요청 헤더의 Host 값을 서버의 호스트와 일치하도록 변경한다. 이를 통해 클라이언트의 요청을 target에 설정된 도메인에서 온 것 처럼 변경할 수 있다.
      },
    },
  },
});

```