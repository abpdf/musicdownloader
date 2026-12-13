<script>
  import './styles.scss';
  import { fade } from 'svelte/transition';
  import { page } from './page.svelte.js';
  let showMIT = $state(false);
  let showApache = $state(false);
  let reset_path = $state(0);
  let dark = $state(localStorage.getItem("dark")==="true"?true:false);
  window.forceRefresh = () => reset_path++;
  import Apache from './apache.svelte';
  import Mit from './mit.svelte';
  import Netease from './netease.svelte';
  import { invoke } from "@tauri-apps/api/core";
/*
  function sum() {
            let num=0;
            for (let i = 0; i < localStorage.length; i++) {
                const key = localStorage.key(i);
                if (key && key.startsWith("flag_")) {
                    num++
                }
            }
            return num;
        }
*///todo!
  $effect(()=>{
    if (dark===true) {
      document.body.classList.add("is-dark");
    } else {
      document.body.classList.remove("is-dark");
    }
  });
</script>

<style>
  @media (max-width: 400px) {
  audio {
    transform: scale(0.8);
  }
}
</style>

<main class="p-strip">
  <div class="row">
    <div class="grid-col-large-8 grid-col-start-large-3">
      {#if page.num == 0}
        <div in:fade="{{ duration: 400 }}">
          <!-- 标题行 -->
          <div style="display: flex; justify-content: space-between; align-items: center; margin-bottom: 1rem;">
            <h1 class="p-heading--1">欢迎来到 musicdownloader!</h1>
            <button class="p-button--link" onclick={() => { page.num = 1; }}>关于</button>
          </div>
            <button onclick={()=>{dark=!dark;localStorage.setItem("dark", dark);}}>切换主题</button>
            <h3 class="p-heading--3">用法(通用)：</h3>
            <p>搜索歌名或歌手，点击结果，你的下载将自动开始。</p>
            <p>音频文件（mp3、aac）将自动保存。</p>
            {#key reset_path}
            {#await invoke("is_android") then isAndroid}
                {#if isAndroid}
                    <p>保存位置：系统Music文件夹的musicdownloaded子文件夹里</p>
                {:else}
                    {#await invoke("read_saved_folder") then path}
                    <p>保存位置：{path}</p>
                    <button class="p-button" onclick={()=>{invoke("reset_path")} }>恢复默认</button>
                    {:catch e}
                     <p>保存位置：系统Music文件夹的musicdownloaded子文件夹里</p>
                    {/await}
                    <button class="p-button" onclick={()=>{invoke("pick_and_save_folder")} }>改变保存位置</button>
                {/if}
            {/await}
            {/key}
          <!-- 卡片保留 padding -->
          <div class="p-card--highlighted" style="padding: 2rem;">
            <h2 class="p-heading--2">通过 祈杰のMeting-API 下载</h2>
            <!--<p>已经通过这个api下过{sum()}首歌了！</p>-->
            <button class="p-button--positive" onclick={()=>{page.num = 2;} }>开始</button>
          </div>
       
          <div class="p-card--highlighted" style="padding: 2rem;">
            <h2 class="p-heading--2">从gequhai下载</h2>
            <a class="p-button--positive" href="https://www.gequhai.com">开始</a>
          </div>
           </div>


      {:else if page.num == 1}
        <div in:fade="{{ duration: 400 }}">
          <!-- 返回按钮 -->
          <div style="margin-bottom: 1rem;">
            <button class="p-button" onclick={() => { page.num = 0; }}>← 返回</button>
          </div>

          <!-- 卡片保留 padding -->
          <div class="p-card--highlighted" style="padding: 2rem;">
            <p>musicdownloader 是一个音乐下载器，旨在用最少的操作下载音乐。</p>
            <p>本软件使用的API均由第三方免费提供。不保障可用性。请不要滥用。</p>

            <hr class="p-divider" style="margin: 1.5rem 0;" />
            <p>本软件是开源软件。使用MIT或Apache 2.0开源协议。你可以<a class="p-button--link" href="https://github.com/abpdf/musicdownloader" target="_blank">在此处</a>查看源代码。</p>

            <!-- MIT -->
            <div style="margin-bottom: 0.5rem;">
              <div
                style="cursor: pointer; user-select: none; display: flex; justify-content: space-between; align-items: center; padding: 0.5rem 0;"
                onclick={() => { showMIT = !showMIT; }}
              >
                <strong>MIT License</strong>
                <span>{showMIT ? '▾' : '▸'}</span>
              </div>
              {#if showMIT}
                <div in:fade="{{ duration: 400 }}" style="padding-left: 1rem; color: #666;">
                  <p><Mit /></p>
                </div>
              {/if}
            </div>

            <!-- Apache -->
            <div>
              <div
                style="cursor: pointer; user-select: none; display: flex; justify-content: space-between; align-items: center; padding: 0.5rem 0;"
                onclick={() => { showApache = !showApache; }}
              >
                <strong>Apache License 2.0</strong>
                <span>{showApache ? '▾' : '▸'}</span>
              </div>
              {#if showApache}
                <div in:fade="{{ duration: 400 }}" style="padding-left: 1rem; color: #666;">
                  <p><Apache /></p>
                </div>
              {/if}
            </div>
          </div>
        </div>
      {:else if page.num ==2}
      <div in:fade="{{ duration: 400 }}">
        <Netease />
      </div>
      {/if}
    </div>
  </div>

 {#if page.song!==undefined}
 <!-- ② 常驻底部:flex 一行,不用 col -->
  <footer class={dark ?"l-footer is-shallow p-strip--dark":"l-footer p-strip--light is-shallow"}
          style="position: fixed; left: 0; right: 0; bottom: 0;z-index: 100;
                 padding-bottom: env(safe-area-inset-bottom);">

    <div style="display: flex; align-items: center; gap: .75rem;
                max-width: 80rem; margin: 0 auto; padding: 0 1.5rem;">
    {#if typeof page.song==="number"}
{#await fetch(`https://ncm-api.prod.gbclstudio.cn/mv/url?id=${page.song}&r=1080`).then(r => r.json())}
  <p>加载中</p>
{:then u}
  {#if u?.data?.url}
    <video controls autoplay src={u.data.url.replace(/^http:\/\//, "https://")} style={page.full===false?"display:block;width:100%;height:auto;max-width:95%;max-height:75vh;object-fit:contain;background:#80808015;":"position: fixed;inset: 0;width: 100vw;height: 100vh;height: 100dvh;z-index: 999;background:#000;"}></video>
  {:else}
    <p>无法获取视频地址</p>
  {/if}
{:catch error}
  <p>Something went wrong: {error.message}</p>
{/await}
    {:else}
      <!-- 封面(不压缩) -->
      <img src={page.song.pic}
           width="48" height="48" alt="封面"
           style="flex: 0 0 auto; border-radius: .25rem; object-fit: cover;">

      <!-- 中间:标题 + 音频(可伸缩,min-width:0 让省略号生效) -->
      <div style="flex: 1 1 auto; min-width: 0;">
        <p class="p-heading--5 u-no-margin--bottom u-truncate">{page.song.name}</p>
        <audio controls autoplay preload="auto"
               src={page.song.url}
               style="width: 100%; height: 32px;zoom:0.7;">
        </audio>
      </div>

    {/if}
    {#if typeof page.song==="number"}
    <div>
            <!-- 关闭按钮(不压缩) -->
      <button class="p-button--base"
              aria-label="关闭"
              style="flex: 0 0 auto; margin: 0; padding: .25rem;"
              onclick={() => { page.song=undefined}}
              >
        <i class="p-icon--close">关闭</i>
      </button>
      <br />
            <button class={"p-button--base"+ (page.full===false?"":+(dark ?"p-strip--dark":"p-strip--light"))}
              aria-label="全屏"
              style={""+(page.full===false?"margin: 0;padding: .25rem;":"padding: .5rem; position: fixed; right: 4vh; top: 2vh; z-index:9999;width: auto;")}
              onclick={() => { page.full=!page.full;}}
              >
        <i class="p-icon--fullscreen">全屏</i>

      </button>
    </div>
    {:else}
      <!-- 关闭按钮(不压缩) -->
      <button class="p-button--base"
              aria-label="关闭"
              style="flex: 0 0 auto; margin: 0; padding: .25rem;"
              onclick={() => { page.song=undefined}}
              >
        <i class="p-icon--close">关闭</i>
      </button>
    {/if}

    </div>
  </footer>
{/if}

</main>