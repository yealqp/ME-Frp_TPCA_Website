<template>
  <div>
    <!-- 页面标题 -->
    <div class="mb-8">
      <div class="flex items-center space-x-4 mb-4">
        <img src="/images/icon/gr-logo-128.png" alt="MeFrp-GR-Client"
          class="w-14 h-14 rounded-xl bg-white object-contain ring-1 ring-white/15" />
        <div>
          <h1 class="text-3xl font-bold text-white">MeFrp-GR-Client</h1>
          <p class="text-gray-400">基于 Go + Wails v3 的 ME Frp 多平台客户端</p>
        </div>
      </div>

      <div class="flex flex-wrap gap-2">
        <span class="px-2 py-1 text-xs font-medium rounded-full bg-primary-500/20 text-primary-400">Go</span>
        <span class="px-2 py-1 text-xs font-medium rounded-full bg-blue-500/20 text-blue-400">Wails v3</span>
        <span class="px-2 py-1 text-xs font-medium rounded-full bg-green-500/20 text-green-400">Windows</span>
        <span class="px-2 py-1 text-xs font-medium rounded-full bg-emerald-500/20 text-emerald-400">Android</span>
        <span class="px-2 py-1 text-xs font-medium rounded-full bg-orange-500/20 text-orange-400">Linux</span>
        <span class="px-2 py-1 text-xs font-medium rounded-full bg-cyan-500/20 text-cyan-400">fnOS</span>
        <span class="px-2 py-1 text-xs font-medium rounded-full bg-yellow-500/20 text-yellow-400">简洁易上手</span>
      </div>
    </div>

    <!-- 项目介绍 -->
    <div ref="introRef" class="mb-8 glass-card rounded-xl overflow-hidden scroll-animate hover-lift"
      :class="{ 'visible': introVisible }">
      <div class="p-6 border-b border-white/10">
        <h2 class="text-xl font-semibold text-white">项目介绍</h2>
      </div>

      <div class="p-6 space-y-4 text-gray-300">
        <p>
          <strong class="text-primary-400">MeFrp-GR-Client</strong> 是由
          <strong class="text-primary-400">Guoran_11</strong> 使用
          <strong class="text-primary-400">Go + Wails v3</strong> 开发的 ME Frp 多平台客户端，现已支持
          <strong class="text-primary-400">Windows 桌面版</strong>、<strong class="text-primary-400">Android 版</strong>、
          <strong class="text-primary-400">Linux 无头网页版</strong> 与 <strong class="text-primary-400">飞牛 fnOS 应用包</strong>。
          Windows 版打包为单个可执行文件（约 15 MB），界面由系统自带的 WebView2 渲染，无需安装任何运行时；
          Android 版为 APK 安装包；Linux 与 fnOS 版以无头服务运行，通过浏览器访问与桌面端一致的完整控制台。
        </p>
        <p>
          客户端覆盖了 ME Frp 公开 API 中日常会用到的功能：登录（账号密码 / 访问令牌 / 通行密钥）、隧道管理、节点监控、签到、公告、用户中心与流量历史、免费 SSL 证书（ACME DNS-01）；
          同时负责托管本地官方 mefrpc 进程——启动隧道前自动查询并下载最新客户端，校验通过后再用生成好的 TOML 配置拉起（Android 版已内置官方 mefrpc）。
        </p>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
          <div>
            <h3 class="text-lg font-semibold text-white mb-3 flex items-center gap-2">
              <UIcon name="i-lucide-sparkles" class="size-5 text-primary-400" />
              主要特性
            </h3>
            <ul class="space-y-2">
              <li class="flex items-start space-x-2">
                <UIcon name="i-lucide-check-circle" class="size-4 text-primary-400 mt-0.5 flex-shrink-0" />
                <span>隧道全生命周期：独立创建隧道页（仿官网 CreateProxy），支持编辑、启用/禁用、强制下线与删除</span>
              </li>
              <li class="flex items-start space-x-2">
                <UIcon name="i-lucide-check-circle" class="size-4 text-primary-400 mt-0.5 flex-shrink-0" />
                <span>官方 mefrpc 自动下载与 SHA-256 校验，启动前按需更新；Android 版内置官方启动文件</span>
              </li>
              <li class="flex items-start space-x-2">
                <UIcon name="i-lucide-check-circle" class="size-4 text-primary-400 mt-0.5 flex-shrink-0" />
                <span>账号密码 / 访问令牌（Token）/ 通行密钥登录，内置官方人机验证</span>
              </li>
              <li class="flex items-start space-x-2">
                <UIcon name="i-lucide-check-circle" class="size-4 text-primary-400 mt-0.5 flex-shrink-0" />
                <span>控制面板、重要公告、每日签到、用户中心与流量历史（使用 + 剩余双曲线，单位可选）</span>
              </li>
              <li class="flex items-start space-x-2">
                <UIcon name="i-lucide-check-circle" class="size-4 text-primary-400 mt-0.5 flex-shrink-0" />
                <span>节点监控：按区域分组折叠 + 离线节点地图，显示负载、带宽与可用协议</span>
              </li>
              <li class="flex items-start space-x-2">
                <UIcon name="i-lucide-check-circle" class="size-4 text-primary-400 mt-0.5 flex-shrink-0" />
                <span>免费 SSL 证书：ACME DNS-01（手动 TXT / Cloudflare / 阿里云 / 腾讯云 DNSPod），支持泛域名</span>
              </li>
              <li class="flex items-start space-x-2">
                <UIcon name="i-lucide-check-circle" class="size-4 text-primary-400 mt-0.5 flex-shrink-0" />
                <span>FRPC 实时日志面板，异常退出按 2s / 4s / 8s 自动重启（最多 3 次）</span>
              </li>
              <li class="flex items-start space-x-2">
                <UIcon name="i-lucide-check-circle" class="size-4 text-primary-400 mt-0.5 flex-shrink-0" />
                <span>Apple HIG 风格界面（浅色 / 深色），Windows 版支持自绘标题栏、系统托盘与自动更新</span>
              </li>
            </ul>
          </div>

          <div>
            <h3 class="text-lg font-semibold text-white mb-3 flex items-center gap-2">
              <UIcon name="i-lucide-monitor" class="size-5 text-primary-400" />
              系统要求
            </h3>
            <ul class="space-y-2">
              <li class="flex items-start space-x-2">
                <UIcon name="i-lucide-app-window" class="size-4 text-primary-400 mt-0.5 flex-shrink-0" />
                <span>Windows 10 / Windows 11（x64），Microsoft Edge WebView2 Runtime（Windows 11 自带）</span>
              </li>
              <li class="flex items-start space-x-2">
                <UIcon name="i-lucide-smartphone" class="size-4 text-primary-400 mt-0.5 flex-shrink-0" />
                <span>Android 7.0 及以上（arm64-v8a / armeabi-v7a）</span>
              </li>
              <li class="flex items-start space-x-2">
                <UIcon name="i-lucide-server" class="size-4 text-primary-400 mt-0.5 flex-shrink-0" />
                <span>Linux（x86_64 / arm64）：systemd 发行版，或 Docker / Alpine / OpenWrt 等无 systemd 环境</span>
              </li>
              <li class="flex items-start space-x-2">
                <UIcon name="i-lucide-box" class="size-4 text-primary-400 mt-0.5 flex-shrink-0" />
                <span>飞牛 fnOS 0.9.0 及以上（x86 / arm）</span>
              </li>
              <li class="flex items-start space-x-2">
                <UIcon name="i-lucide-globe" class="size-4 text-primary-400 mt-0.5 flex-shrink-0" />
                <span>可访问 mefrp.com 与节点地址的网络环境</span>
              </li>
            </ul>
          </div>
        </div>

        <p class="text-xs text-gray-500">
          说明：部分代码与文档由 AI 辅助完成，作者已理解并可维护全部代码。
        </p>
      </div>
    </div>

    <!-- 多平台支持 -->
    <div class="mb-8 glass-card rounded-xl overflow-hidden hover-lift">
      <div class="p-6 border-b border-white/10">
        <h2 class="text-xl font-semibold text-white">多平台支持</h2>
      </div>

      <div class="p-6 space-y-4 text-gray-300">
        <p class="text-sm">
          同一套 Go 后端与前端界面，覆盖桌面、手机与 NAS 场景。可在
          <a :href="downloadUrl" target="_blank" rel="noopener" class="text-primary-400 hover:underline">OpenList 下载页</a>
          按平台选择对应文件。
        </p>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <!-- Windows -->
          <div class="bg-white/5 rounded-lg p-4 hover:bg-white/10 transition-smooth">
            <h3 class="text-lg font-semibold text-white mb-2 flex items-center gap-2">
              <UIcon name="i-lucide-monitor" class="size-5 text-primary-400" />
              Windows 桌面版
            </h3>
            <ul class="space-y-1.5 text-sm text-gray-300">
              <li>Go + Wails v3 原生桌面应用，单文件绿色版（约 15 MB），无需安装运行时</li>
              <li>自绘标题栏、系统托盘（关闭到托盘）、侧边栏折叠、退出登录二次确认</li>
              <li>启动前自动检查 GitHub Release 更新，支持国内加速下载、进度条与自动安装重启</li>
              <li>首次启动隧道时自动下载官方 mefrpc，SHA-256 校验通过后原子替换</li>
            </ul>
          </div>

          <!-- Android -->
          <div class="bg-white/5 rounded-lg p-4 hover:bg-white/10 transition-smooth">
            <h3 class="text-lg font-semibold text-white mb-2 flex items-center gap-2">
              <UIcon name="i-lucide-smartphone" class="size-5 text-primary-400" />
              Android 版
            </h3>
            <ul class="space-y-1.5 text-sm text-gray-300">
              <li>APK 安装包，提供 <code class="text-primary-400">arm64-v8a</code> 与 <code class="text-primary-400">armeabi-v7a</code> 两种架构</li>
              <li>Go 后端 + 系统 WebView 壳，界面与桌面端一致；已适配手机端布局（抽屉侧边栏、底部 Sheet、安全区）</li>
              <li>内置官方 mefrpc 启动文件，无需首次下载；支持 Android 7.0 ～ 16+（minSdk 24 / targetSdk 34）</li>
              <li>建议使用 Token 登录；账号密码登录支持页内人机验证，自动填入验证码并提交</li>
            </ul>
          </div>

          <!-- Linux -->
          <div class="bg-white/5 rounded-lg p-4 hover:bg-white/10 transition-smooth">
            <h3 class="text-lg font-semibold text-white mb-2 flex items-center gap-2">
              <UIcon name="i-lucide-server" class="size-5 text-primary-400" />
              Linux 无头网页版
            </h3>
            <ul class="space-y-1.5 text-sm text-gray-300">
              <li>单个静态二进制（CGO 关闭，不依赖系统库与图形环境），支持 <code class="text-primary-400">x86_64(amd64)</code> 与 <code class="text-primary-400">arm64(aarch64)</code></li>
              <li>systemd 发行版自动注册 <code class="text-primary-400">mefrp-gr-client.service</code> 并开机自启；Docker / Alpine / OpenWrt 等无 systemd 环境回退 <code class="text-primary-400">mefrp-gr-client-ctl</code> 进程管理</li>
              <li>提供 <code class="text-primary-400">install.sh</code> 一键安装与服务器在线安装脚本 <code class="text-primary-400">install-remote.sh</code>，默认监听 19988 端口</li>
              <li>浏览器打开 <code class="text-primary-400">http://&lt;服务器IP&gt;:19988/</code> 即可使用，手机浏览器同样适配</li>
            </ul>
          </div>

          <!-- fnOS -->
          <div class="bg-white/5 rounded-lg p-4 hover:bg-white/10 transition-smooth">
            <h3 class="text-lg font-semibold text-white mb-2 flex items-center gap-2">
              <UIcon name="i-lucide-box" class="size-5 text-primary-400" />
              飞牛 fnOS 应用包
            </h3>
            <ul class="space-y-1.5 text-sm text-gray-300">
              <li><code class="text-primary-400">.fpk</code> 应用包，提供 x86 与 arm 两种架构，在 fnOS「应用中心 → 手动安装」即可安装</li>
              <li>同一套前端的无头网页版，由飞牛桌面图标以 iframe 打开；同源 CGI 反代访问 <code class="text-primary-400">127.0.0.1:19988</code>，不直接暴露到局域网</li>
              <li>隧道管理、流量统计、免费 SSL 证书（DNS-01）、FRPC 日志等功能与桌面版一致</li>
              <li>数据持久化在 <code class="text-primary-400">/vol&#123;N&#125;/@appdata/mefrp-gr-client/data</code>，升级 / 重装保留</li>
            </ul>
          </div>
        </div>
      </div>
    </div>

    <!-- 界面预览 -->
    <div ref="previewRef" class="mb-8 glass-card rounded-xl overflow-hidden scroll-animate hover-lift"
      :class="{ 'visible': previewVisible }">
      <div class="p-6 border-b border-white/10">
        <h2 class="text-xl font-semibold text-white">界面预览</h2>
      </div>

      <div class="p-6">
        <div class="relative rounded-lg overflow-hidden bg-gray-900/50">
          <div class="relative w-full aspect-[16/10] flex items-center justify-center">
            <img :key="currentImageIndex" :src="previewImages[currentImageIndex].src"
              :alt="previewImages[currentImageIndex].alt + ' - MeFrp-GR-Client 界面截图'"
              class="max-w-full max-h-full object-contain cursor-pointer" loading="lazy"
              @click="openImageModal(currentImageIndex)" />

            <div class="absolute bottom-0 left-0 right-0 bg-gradient-to-t from-black/80 to-transparent p-4">
              <p class="text-white text-center font-medium">{{ previewImages[currentImageIndex].alt }}</p>
            </div>
          </div>

          <button @click="previousImage"
            class="absolute left-4 top-1/2 transform -translate-y-1/2 bg-black/50 hover:bg-black/70 text-white p-2 rounded-full transition-colors"
            :disabled="previewImages.length <= 1">
            <UIcon name="i-lucide-chevron-left" class="size-5" />
          </button>

          <button @click="nextImage"
            class="absolute right-4 top-1/2 transform -translate-y-1/2 bg-black/50 hover:bg-black/70 text-white p-2 rounded-full transition-colors"
            :disabled="previewImages.length <= 1">
            <UIcon name="i-lucide-chevron-right" class="size-5" />
          </button>
        </div>

        <!-- 指示器 -->
        <div class="mt-4 flex justify-center items-center space-x-2">
          <button v-for="(image, index) in previewImages" :key="'dot-' + index" @click="currentImageIndex = index"
            class="h-2 rounded-full transition-all"
            :class="index === currentImageIndex ? 'bg-primary-400 w-6' : 'bg-white/20 w-2 hover:bg-white/40'"
            :aria-label="image.alt" />
        </div>

        <!-- Android 端截图 -->
        <div class="mt-8 pt-6 border-t border-white/10">
          <div class="flex items-center justify-between mb-4">
            <h3 class="text-base font-semibold text-white flex items-center gap-2">
              <UIcon name="i-lucide-smartphone" class="size-5 text-primary-400" />
              Android 端
            </h3>
            <span class="text-xs text-gray-500">点击图片可放大查看</span>
          </div>
          <div class="grid grid-cols-3 gap-3 sm:gap-4 max-w-md mx-auto">
            <button v-for="(image, index) in androidImages" :key="'android-' + index" type="button"
              class="group relative rounded-xl overflow-hidden bg-gray-900/50 ring-1 ring-white/10 hover:ring-primary-400/60 transition-all cursor-pointer"
              :aria-label="image.alt" @click="openAndroidImage(index)">
              <img :src="image.src" :alt="image.alt + ' - MeFrp-GR-Client Android 端截图'"
                class="w-full aspect-[1081/2280] object-cover group-hover:scale-[1.02] transition-transform"
                loading="lazy" />
            </button>
          </div>
          <p class="text-center text-xs text-gray-500 mt-3">
            Android 端：登录页、页内人机验证弹窗与控制面板
          </p>
        </div>
      </div>
    </div>

    <!-- 图片放大模态框 -->
    <Teleport to="body">
      <div v-if="showImageModal" class="fixed inset-0 z-50 flex items-center justify-center bg-black/80 backdrop-blur-sm"
        @click="showImageModal = false">
        <div class="relative max-w-[90vw] max-h-[90vh]">
          <img :src="modalImage.src" :alt="modalImage.alt" class="max-w-full max-h-[90vh] object-contain rounded-lg" />
          <button @click="showImageModal = false"
            class="absolute top-4 right-4 bg-black/50 hover:bg-black/70 text-white p-2 rounded-full transition-colors">
            <UIcon name="i-lucide-x" class="size-5" />
          </button>
          <p class="text-white text-center mt-4 font-medium">{{ modalImage.alt }}</p>
        </div>
      </div>
    </Teleport>

    <!-- 下载安装 -->
    <div ref="downloadRef" class="mb-8 glass-card rounded-xl overflow-hidden scroll-animate hover-lift"
      :class="{ 'visible': downloadVisible }">
      <div class="p-6 border-b border-white/10">
        <h2 class="text-xl font-semibold text-white">下载安装</h2>
      </div>

      <div class="p-6 space-y-6">
        <div class="text-center">
          <UButton size="lg" color="primary" :to="downloadUrl" target="_blank" class="btn-glow cursor-pointer">
            <UIcon name="i-lucide-download" class="size-5 mr-2" />
            前往下载页（选择平台）
          </UButton>
          <p class="text-gray-400 text-sm mt-3">
            下载页按平台分类（Android / Windows / linux / fnos），进入对应目录选择文件即可。
            也可以前往 <a :href="githubUrl + '/releases'" target="_blank" rel="noopener" class="text-primary-400 hover:underline">GitHub Releases</a> 下载 Windows 版。
          </p>
        </div>

        <div class="p-4 rounded-lg bg-blue-500/10 border border-blue-500/20">
          <div class="flex items-start space-x-3">
            <UIcon name="i-lucide-shield-alert" class="size-5 text-blue-400 mt-0.5 flex-shrink-0" />
            <div>
              <h4 class="font-semibold text-blue-400">运行提示</h4>
              <p class="text-gray-300 text-sm mt-1">
                程序未做代码签名：Windows 首次运行时 SmartScreen 可能提示「未知发布者」，点击「更多信息 → 仍要运行」即可；
                Android 安装 APK 需允许「安装未知来源应用」。
                若安全软件误报，请将程序和客户端目录加入信任，否则下载或启动 mefrpc 时可能被拦截。
              </p>
            </div>
          </div>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
          <!-- Windows 安装步骤 -->
          <div class="bg-white/5 rounded-lg p-4 hover:bg-white/10 transition-smooth">
            <h3 class="text-base font-semibold text-white mb-3 flex items-center gap-2">
              <UIcon name="i-lucide-monitor" class="size-5 text-primary-400" />
              Windows 桌面版
            </h3>
            <ol class="space-y-2 text-gray-300 text-sm">
              <li class="flex items-start space-x-3">
                <span class="flex-shrink-0 w-5 h-5 bg-primary-500/20 text-primary-400 rounded-full flex items-center justify-center text-xs font-bold">1</span>
                <span>下载 <code class="text-primary-400">MeFrp-GR-Client.exe</code>，放到任意目录</span>
              </li>
              <li class="flex items-start space-x-3">
                <span class="flex-shrink-0 w-5 h-5 bg-primary-500/20 text-primary-400 rounded-full flex items-center justify-center text-xs font-bold">2</span>
                <span>双击运行；首次启动隧道时会自动下载官方 mefrpc 到数据目录</span>
              </li>
              <li class="flex items-start space-x-3">
                <span class="flex-shrink-0 w-5 h-5 bg-primary-500/20 text-primary-400 rounded-full flex items-center justify-center text-xs font-bold">3</span>
                <span>使用「账号密码登录」（按提示完成人机验证）、「Token 登录」或「通行密钥登录」</span>
              </li>
              <li class="flex items-start space-x-3">
                <span class="flex-shrink-0 w-5 h-5 bg-primary-500/20 text-primary-400 rounded-full flex items-center justify-center text-xs font-bold">4</span>
                <span>侧边栏「创建隧道」选择节点并创建，回到「隧道管理」点击「启动隧道」</span>
              </li>
            </ol>
          </div>

          <!-- Android 安装步骤 -->
          <div class="bg-white/5 rounded-lg p-4 hover:bg-white/10 transition-smooth">
            <h3 class="text-base font-semibold text-white mb-3 flex items-center gap-2">
              <UIcon name="i-lucide-smartphone" class="size-5 text-primary-400" />
              Android 版
            </h3>
            <ol class="space-y-2 text-gray-300 text-sm">
              <li class="flex items-start space-x-3">
                <span class="flex-shrink-0 w-5 h-5 bg-primary-500/20 text-primary-400 rounded-full flex items-center justify-center text-xs font-bold">1</span>
                <span>下载对应架构的 APK（<code class="text-primary-400">arm64-v8a</code> 或 <code class="text-primary-400">armeabi-v7a</code>）</span>
              </li>
              <li class="flex items-start space-x-3">
                <span class="flex-shrink-0 w-5 h-5 bg-primary-500/20 text-primary-400 rounded-full flex items-center justify-center text-xs font-bold">2</span>
                <span>安装并允许「安装未知来源应用」</span>
              </li>
              <li class="flex items-start space-x-3">
                <span class="flex-shrink-0 w-5 h-5 bg-primary-500/20 text-primary-400 rounded-full flex items-center justify-center text-xs font-bold">3</span>
                <span>打开后等待本地服务启动进入登录页，建议使用 Token 登录</span>
              </li>
              <li class="flex items-start space-x-3">
                <span class="flex-shrink-0 w-5 h-5 bg-primary-500/20 text-primary-400 rounded-full flex items-center justify-center text-xs font-bold">4</span>
                <span>已内置官方 mefrpc，登录后即可创建并启动隧道</span>
              </li>
            </ol>
          </div>

          <!-- Linux 安装步骤 -->
          <div class="bg-white/5 rounded-lg p-4 hover:bg-white/10 transition-smooth">
            <h3 class="text-base font-semibold text-white mb-3 flex items-center gap-2">
              <UIcon name="i-lucide-server" class="size-5 text-primary-400" />
              Linux 无头网页版
            </h3>
            <ol class="space-y-2 text-gray-300 text-sm">
              <li class="flex items-start space-x-3">
                <span class="flex-shrink-0 w-5 h-5 bg-primary-500/20 text-primary-400 rounded-full flex items-center justify-center text-xs font-bold">1</span>
                <span>下载对应架构压缩包（amd64 / arm64）并解压后执行 <code class="text-primary-400">sudo sh install.sh</code>；也可以直接在线安装：<code class="text-primary-400 break-all">curl -fsSL https://openlist.guo-ran.top:5244/d/MeFrp-GR-Client/download/linux/install-remote.sh | sudo bash</code></span>
              </li>
              <li class="flex items-start space-x-3">
                <span class="flex-shrink-0 w-5 h-5 bg-primary-500/20 text-primary-400 rounded-full flex items-center justify-center text-xs font-bold">2</span>
                <span>离线包解压后执行 <code class="text-primary-400">sudo sh install.sh</code>（支持 <code class="text-primary-400">--port</code> / <code class="text-primary-400">--host</code> / <code class="text-primary-400">--open-firewall</code> 等参数）</span>
              </li>
              <li class="flex items-start space-x-3">
                <span class="flex-shrink-0 w-5 h-5 bg-primary-500/20 text-primary-400 rounded-full flex items-center justify-center text-xs font-bold">3</span>
                <span>浏览器打开 <code class="text-primary-400">http://&lt;服务器IP&gt;:19988/</code>，使用 Token 或账号密码登录</span>
              </li>
              <li class="flex items-start space-x-3">
                <span class="flex-shrink-0 w-5 h-5 bg-primary-500/20 text-primary-400 rounded-full flex items-center justify-center text-xs font-bold">4</span>
                <span>公网服务器建议加 <code class="text-primary-400">--host 127.0.0.1</code>，通过 SSH 隧道或带鉴权的反向代理访问</span>
              </li>
            </ol>
          </div>

          <!-- fnOS 安装步骤 -->
          <div class="bg-white/5 rounded-lg p-4 hover:bg-white/10 transition-smooth">
            <h3 class="text-base font-semibold text-white mb-3 flex items-center gap-2">
              <UIcon name="i-lucide-box" class="size-5 text-primary-400" />
              飞牛 fnOS 应用包
            </h3>
            <ol class="space-y-2 text-gray-300 text-sm">
              <li class="flex items-start space-x-3">
                <span class="flex-shrink-0 w-5 h-5 bg-primary-500/20 text-primary-400 rounded-full flex items-center justify-center text-xs font-bold">1</span>
                <span>下载对应架构的 <code class="text-primary-400">.fpk</code>（x86 / arm）</span>
              </li>
              <li class="flex items-start space-x-3">
                <span class="flex-shrink-0 w-5 h-5 bg-primary-500/20 text-primary-400 rounded-full flex items-center justify-center text-xs font-bold">2</span>
                <span>打开 fnOS 网页管理端 →「应用中心」→ 右上角「手动安装」，选择 fpk 安装</span>
              </li>
              <li class="flex items-start space-x-3">
                <span class="flex-shrink-0 w-5 h-5 bg-primary-500/20 text-primary-400 rounded-full flex items-center justify-center text-xs font-bold">3</span>
                <span>点击桌面上的 MeFrp-GR-Client 图标打开，建议使用 Token 登录</span>
              </li>
              <li class="flex items-start space-x-3">
                <span class="flex-shrink-0 w-5 h-5 bg-primary-500/20 text-primary-400 rounded-full flex items-center justify-center text-xs font-bold">4</span>
                <span>隧道本地地址填写 NAS 本机服务（如 <code class="text-primary-400">127.0.0.1:5000</code>）</span>
              </li>
            </ol>
          </div>
        </div>
      </div>
    </div>

    <!-- 使用指南 -->
    <div ref="guideRef" class="mb-8 glass-card rounded-xl overflow-hidden scroll-animate hover-lift"
      :class="{ 'visible': guideVisible }">
      <div class="p-6 border-b border-white/10">
        <h2 class="text-xl font-semibold text-white">使用指南</h2>
      </div>

      <div class="p-6 space-y-6">
        <div class="bg-white/5 rounded-lg p-4 hover:bg-white/10 transition-smooth">
          <h3 class="text-lg font-semibold text-white mb-2 flex items-center gap-2">
            <UIcon name="i-lucide-log-in" class="size-5 text-primary-400" />
            登录与人机验证
          </h3>
          <p class="text-gray-300 text-sm mb-3">
            支持「账号密码登录」「访问令牌（Token）登录」与「通行密钥登录」三种方式。账号密码登录需要先完成官方人机验证：
            点击登录后会在应用内窗口打开官方验证页面（加载失败时自动回退到系统浏览器），完成挑战并复制页面给出的验证码，
            回到主窗口即可自动填入并提交；Linux 与 fnOS 版在页面内弹窗完成验证。
          </p>
          <div class="text-gray-400 text-xs">
            登录会话使用 AES-GCM 加密保存在数据目录的 <code class="text-primary-400">session.dat</code>，密钥单独存放于 <code class="text-primary-400">key.bin</code>，不落盘明文。
          </div>
        </div>

        <div class="bg-white/5 rounded-lg p-4 hover:bg-white/10 transition-smooth">
          <h3 class="text-lg font-semibold text-white mb-2 flex items-center gap-2">
            <UIcon name="i-lucide-network" class="size-5 text-primary-400" />
            隧道管理
          </h3>
          <p class="text-gray-300 text-sm mb-3">
            隧道列表展示每条隧道的类型、节点、本地地址、远程端口或域名以及在线状态，支持编辑、启用/禁用、强制下线与删除。
            侧边栏「创建隧道」进入独立创建页：先按区域（中国大陆 / 中国香港·澳门·台湾地区 / 海外）选择节点，
            再按节点能力填写 TCP / UDP / 建站（HTTP / HTTPS）参数，可配置回源、域名、证书、传输协议、访问控制与 HTTP 规则等。
          </p>
          <p class="text-gray-400 text-xs">
            启动前会把所选隧道合并为一份 <code class="text-primary-400">frpc.toml</code>（结构化合并，并剔除 frpc 客户端不支持的字段），原配置保留为 <code class="text-primary-400">frpc.toml.bak</code>。
          </p>
        </div>

        <div class="bg-white/5 rounded-lg p-4 hover:bg-white/10 transition-smooth">
          <h3 class="text-lg font-semibold text-white mb-2 flex items-center gap-2">
            <UIcon name="i-lucide-refresh-cw" class="size-5 text-primary-400" />
            启动隧道与客户端自动更新
          </h3>
          <p class="text-gray-300 text-sm mb-3">
            每次点击「启动隧道」时，客户端会先调用官方 <code class="text-primary-400">/public/downloads/resolve</code> 接口查询最新 MEFrp-Core 版本，
            与本地 <code class="text-primary-400">client.json</code> 比较；缺失或版本过期时下载压缩包，校验文件大小与 SHA-256，
            解压并校验可执行文件魔数后原子替换（旧版保留为 <code class="text-primary-400">mefrpc.exe.old</code>），随后用生成的配置启动 mefrpc。
          </p>
          <p class="text-gray-400 text-xs">
            已有旧进程会先被停止，避免替换文件时被占用；下载或校验失败时会在日志中给出明确原因。Android 版已内置官方 mefrpc，无需首次下载。
          </p>
        </div>

        <div class="bg-white/5 rounded-lg p-4 hover:bg-white/10 transition-smooth">
          <h3 class="text-lg font-semibold text-white mb-2 flex items-center gap-2">
            <UIcon name="i-lucide-terminal" class="size-5 text-primary-400" />
            运行日志与自动重启
          </h3>
          <p class="text-gray-300 text-sm mb-3">
            mefrpc 的 stdout / stderr 会写入数据目录的 <code class="text-primary-400">frpc.out.log</code>，
            界面上的「运行日志」实时尾随并分行展示（自动去除终端颜色码）。
          </p>
          <p class="text-gray-400 text-xs">
            进程异常退出时按 2s / 4s / 8s 自动重启（最多 3 次）；手动点击「停止隧道」后不会重启，状态区会区分「运行中 / 已停止 / 正在重启 / 已崩溃」。
          </p>
        </div>

        <div class="bg-white/5 rounded-lg p-4 hover:bg-white/10 transition-smooth">
          <h3 class="text-lg font-semibold text-white mb-2 flex items-center gap-2">
            <UIcon name="i-lucide-activity" class="size-5 text-primary-400" />
            节点监控与用户中心
          </h3>
          <p class="text-gray-300 text-sm">
            节点页按「中国大陆 / 中国香港·澳门·台湾地区 / 海外」分组折叠展示每个节点的在线状态、负载、带宽、端口范围与可用协议，并提供离线节点地图；
            创建隧道统一走侧边栏「创建隧道」。控制面板与用户中心提供账号信息、每日签到、重要公告以及流量历史曲线
            （使用流量与剩余流量双曲线，单位可选自动 / TB / GB / MB，本地定时采样剩余流量）。
          </p>
        </div>

        <div class="bg-white/5 rounded-lg p-4 hover:bg-white/10 transition-smooth">
          <h3 class="text-lg font-semibold text-white mb-2 flex items-center gap-2">
            <UIcon name="i-lucide-shield-check" class="size-5 text-primary-400" />
            免费 SSL 证书
          </h3>
          <p class="text-gray-300 text-sm">
            左侧边栏「SSL 证书」页面可免费申请 ACME 证书（DNS-01 验证）：支持手动添加 TXT 记录，或接入 Cloudflare / 阿里云 / 腾讯云 DNSPod 自动验证，支持泛域名；
            证书申请完成后可在本地查看、下载，并同步到 ME Frp 证书库供建站隧道使用。
          </p>
        </div>

        <div class="bg-white/5 rounded-lg p-4 hover:bg-white/10 transition-smooth">
          <h3 class="text-lg font-semibold text-white mb-2 flex items-center gap-2">
            <UIcon name="i-lucide-palette" class="size-5 text-primary-400" />
            主题与外观
          </h3>
          <p class="text-gray-300 text-sm">
            采用 Apple HIG 风格界面，支持浅色 / 深色切换（登录页与主界面同步）；Windows 版还提供自绘标题栏、系统托盘（关闭到托盘）、侧边栏折叠与退出登录二次确认。
          </p>
        </div>

        <div class="bg-white/5 rounded-lg p-4 hover:bg-white/10 transition-smooth">
          <h3 class="text-lg font-semibold text-white mb-2 flex items-center gap-2">
            <UIcon name="i-lucide-folder-cog" class="size-5 text-primary-400" />
            本地数据
          </h3>
          <p class="text-gray-300 text-sm">
            Windows 数据默认保存在 <code class="text-primary-400">%APPDATA%\MeFrp-GR-Client\</code>（可用环境变量 <code class="text-primary-400">MEFRP_DATA_DIR</code> 覆盖）；
            Linux 为 <code class="text-primary-400">/var/lib/mefrp-gr-client</code>；fnOS 为 <code class="text-primary-400">/vol&#123;N&#125;/@appdata/mefrp-gr-client/data</code>；Android 保存在应用私有数据目录。
            包含 <code class="text-primary-400">session.dat</code> / <code class="text-primary-400">key.bin</code>（加密会话）、
            <code class="text-primary-400">mefrp/</code> 与 <code class="text-primary-400">client.json</code>（客户端与版本记录）、
            <code class="text-primary-400">frpc.toml</code>（生成的配置）、<code class="text-primary-400">frpc.out.log</code>（运行日志）、
            <code class="text-primary-400">traffic.json</code>（流量采样）以及 SSL 证书与账户数据。
          </p>
        </div>
      </div>
    </div>

    <!-- 更新记录 -->
    <div ref="updateRef" class="mb-8 glass-card rounded-xl overflow-hidden scroll-animate hover-lift"
      :class="{ 'visible': updateVisible }">
      <div class="p-6 border-b border-white/10">
        <h2 class="text-xl font-semibold text-white">更新记录</h2>
      </div>
      <ChangelogList :updates="updates" :loading="loading" :error="error" :page-size="5" />
    </div>

    <!-- 相关链接 -->
    <div ref="linksRef" class="glass-card rounded-xl overflow-hidden scroll-animate hover-lift"
      :class="{ 'visible': linksVisible }">
      <div class="p-6 border-b border-white/10">
        <h2 class="text-xl font-semibold text-white">相关链接</h2>
      </div>

      <div class="p-6">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
          <a :href="githubUrl" target="_blank" rel="noopener"
            class="glass-card p-4 rounded-lg hover-lift flex items-center space-x-3 cursor-pointer">
            <UIcon name="i-lucide-github" class="size-6 text-primary-400" />
            <div>
              <h3 class="font-medium text-white">GitHub 仓库</h3>
              <p class="text-sm text-gray-400">源码、版本发布与问题反馈</p>
            </div>
          </a>

          <a href="https://www.mefrp.com" target="_blank" rel="noopener"
            class="glass-card p-4 rounded-lg hover-lift flex items-center space-x-3 cursor-pointer">
            <UIcon name="i-lucide-globe" class="size-6 text-primary-400" />
            <div>
              <h3 class="font-medium text-white">ME-Frp 官网</h3>
              <p class="text-sm text-gray-400">注册账号与查看节点</p>
            </div>
          </a>

          <a href="https://apidoc.mefrp.com/" target="_blank" rel="noopener"
            class="glass-card p-4 rounded-lg hover-lift flex items-center space-x-3 cursor-pointer">
            <UIcon name="i-lucide-book-open" class="size-6 text-primary-400" />
            <div>
              <h3 class="font-medium text-white">开放 API 文档</h3>
              <p class="text-sm text-gray-400">客户端对接的官方接口</p>
            </div>
          </a>

          <a :href="downloadUrl" target="_blank" rel="noopener"
            class="glass-card p-4 rounded-lg hover-lift flex items-center space-x-3 cursor-pointer">
            <UIcon name="i-lucide-hard-drive-download" class="size-6 text-primary-400" />
            <div>
              <h3 class="font-medium text-white">下载页</h3>
              <p class="text-sm text-gray-400">按平台选择下载（Windows / Android / Linux / fnOS）</p>
            </div>
          </a>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { SITE_URL, SITE_NAME, OG_IMAGE } from "~/data/constants";

// 使用文档布局
definePageMeta({
  layout: 'docs'
})

// 滚动动画
const { elementRef: introRef, isVisible: introVisible } = useScrollAnimation()
const { elementRef: previewRef, isVisible: previewVisible } = useScrollAnimation()
const { elementRef: downloadRef, isVisible: downloadVisible } = useScrollAnimation()
const { elementRef: guideRef, isVisible: guideVisible } = useScrollAnimation()
const { elementRef: updateRef, isVisible: updateVisible } = useScrollAnimation()
const { elementRef: linksRef, isVisible: linksVisible } = useScrollAnimation()

const githubUrl = 'https://github.com/Guoran-11/MeFrp-GR-Client'
const downloadUrl = 'https://openlist.guo-ran.top:5244/MeFrp-GR-Client/download'

// 界面预览图（托管在 OpenList，匿名直链）
const previewImages = [
  { src: 'https://openlist.guo-ran.top:5244/d/MeFrp-GR-Client/images/screenshot-dashboard.png', alt: '控制面板：账号信息、隧道数量、剩余流量与重要公告' },
  { src: 'https://openlist.guo-ran.top:5244/d/MeFrp-GR-Client/images/screenshot-tunnels.png', alt: '隧道管理：隧道列表与本地 FRPC 客户端状态' },
  { src: 'https://openlist.guo-ran.top:5244/d/MeFrp-GR-Client/images/screenshot-frpc-logs.png', alt: '运行日志：本地 FRPC 客户端与实时日志' },
  { src: 'https://openlist.guo-ran.top:5244/d/MeFrp-GR-Client/images/screenshot-nodes.png', alt: '节点监控：节点状态、负载、带宽与可用协议' },
  { src: 'https://openlist.guo-ran.top:5244/d/MeFrp-GR-Client/images/screenshot-create-tunnel.png', alt: '创建隧道：按节点填写名称、类型与本地地址' },
  { src: 'https://openlist.guo-ran.top:5244/d/MeFrp-GR-Client/images/screenshot-user-center.png', alt: '用户中心：账号信息与流量历史记录' }
]

// Android 端截图（托管在 OpenList，匿名直链）
const androidImages = [
  { src: 'https://openlist.guo-ran.top:5244/d/MeFrp-GR-Client/images/screenshot-android-login.png', alt: 'Android 端：登录页（账号密码 / Token / 通行密钥）' },
  { src: 'https://openlist.guo-ran.top:5244/d/MeFrp-GR-Client/images/screenshot-android-captcha.png', alt: 'Android 端：页内人机验证弹窗' },
  { src: 'https://openlist.guo-ran.top:5244/d/MeFrp-GR-Client/images/screenshot-android-dashboard.png', alt: 'Android 端：控制面板（用户信息与重要公告）' }
]

const currentImageIndex = ref(0)
const showImageModal = ref(false)
const modalImage = ref({ src: '', alt: '' })

const openImageModal = (index: number) => {
  const img = previewImages[index]
  if (!img) return
  modalImage.value = { src: img.src, alt: img.alt }
  showImageModal.value = true
}

const openAndroidImage = (index: number) => {
  const img = androidImages[index]
  if (!img) return
  modalImage.value = { src: img.src, alt: img.alt }
  showImageModal.value = true
}

const nextImage = () => {
  currentImageIndex.value = (currentImageIndex.value + 1) % previewImages.length
}

const previousImage = () => {
  currentImageIndex.value = currentImageIndex.value === 0 ? previewImages.length - 1 : currentImageIndex.value - 1
}

// 更新日志
const { updates, loading, error, fetchChangelog } = useProductChangelog('gr')

onMounted(() => {
  fetchChangelog()
})

// 页面元数据
useHead({
  title: 'MeFrp-GR-Client 文档',
  link: [
    { rel: 'canonical', href: `${SITE_URL}/docs/gr` }
  ],
  script: [
    {
      type: 'application/ld+json',
      innerHTML: JSON.stringify({
        '@context': 'https://schema.org',
        '@type': 'SoftwareApplication',
        name: 'MeFrp-GR-Client',
        applicationCategory: 'NetworkApplication',
        operatingSystem: 'Windows 10, Windows 11, Android 7.0+, Linux, fnOS',
        description: '基于 Go + Wails v3 开发的 ME Frp 多平台客户端，支持 Windows 桌面、Android、Linux 与飞牛 fnOS，提供账号/Token/通行密钥登录、隧道管理、节点监控与官方 mefrpc 自动更新',
        author: { '@type': 'Person', name: 'Guoran_11' },
        offers: {
          '@type': 'Offer',
          price: '0',
          priceCurrency: 'CNY'
        }
      })
    }
  ]
})

// SEO 优化
useSeoMeta({
  title: `MeFrp-GR-Client 文档 | ${SITE_NAME}`,
  ogTitle: `MeFrp-GR-Client 文档 - ${SITE_NAME}`,
  description: 'MeFrp-GR-Client 是由 Guoran_11 使用 Go + Wails v3 开发的 ME Frp 多平台客户端，支持 Windows 桌面、Android、Linux 与飞牛 fnOS，提供账号/Token/通行密钥登录、隧道管理、节点监控、免费 SSL 证书与官方 mefrpc 自动更新。',
  ogDescription: 'MeFrp-GR-Client - 基于 Go + Wails v3 的 ME Frp 多平台客户端',
  ogImage: OG_IMAGE,
  ogUrl: `${SITE_URL}/docs/gr`,
  ogType: 'article',
  twitterCard: 'summary_large_image'
})
</script>
