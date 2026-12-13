# Handoff: Live2D on the blog (hhdqirui/blog)

Written 2026-12-13 for whoever works on the blog next. This repo (`hhdqirui/live2dCDN`) hosts the
Live2D models; the blog site is published from `hhdqirui/blog` to https://hhdqirui.github.io/blog/.

## TL;DR

- This repo now has **273 Azur Lane Live2D models**, tagged as **`0.3`**. jsDelivr serves them fine:
  `https://cdn.jsdelivr.net/gh/hhdqirui/live2dCDN@0.3/live2dv3/assets/<name>/<name>.model3.json`
- The blog still points at tag **`0.2`** and only shows `kalangshitade_2`. Nothing on the live site has changed.
- The blog's Cubism Core is **4.0/4.1**, so it loads only **176** of the 273 models (moc3 v1–v3).
  The other **97** (moc3 v4/v5) need a Cubism 5 core, and maybe a newer renderer.
- **The code you need to edit is not on GitHub.** See "Where the code lives".

## Where the code lives (read this first)

The Live2D widget comes from a customized copy of the theme submodule `themes/hexo-theme-bamboo`:

- `hhdqirui/blog`'s `.gitmodules` points at `https://github.com/yuang01/hexo-theme-bamboo.git`,
  pinned to commit `4668bd1`. **That commit does not exist upstream**, and upstream has no Live2D code.
- The site is published with `hexo deploy` from a local machine. The last `gh-pages` commit is
  "Site updated: 2024-01-13 19:51:11", and no GitHub Actions runs are visible for the repo.
- So the real source is the theme checkout on the machine that last ran `hexo deploy`. If you don't have
  it, rebuild the Live2D pieces from the deployed output in the `gh-pages` branch (paths below).
- Careful: `.github/workflows/deploy.yml` in the blog builds and deploys on every push to `master`, with
  `submodules: recursive`. It would fail on the missing submodule commit, or deploy a site without the
  customized theme. Make sure the theme changes are pushed somewhere reachable before relying on CI.

## How the widget loads today (from `gh-pages`)

1. The theme header layout includes:
   ```html
   <script src="https://cdn.jsdelivr.net/gh/Eikanya/eikanya.github.io@v1.0.0/js/loadmodelHome.js"></script>
   <script src="../../loadmodelHome.ejs"></script>   <!-- broken: 404, template file loaded as script -->
   ```
   It's in `index.html` around line 560. Search the theme's `layout/` for `loadmodelHome` to find the file.
2. That external `loadmodelHome.js` (third-party, pinned, not editable) chains jQuery `$.ajax` loads:
   - `https://cdn.jsdelivr.net/gh/Eikanya/live2dCDN@1.1/live2dv3/pixi/pixi.min.js`
   - `https://cdn.jsdelivr.net/gh/Eikanya/live2dCDN@1.1/live2dv3/framework/live2dcubismpixi.js`
   - `post/live2dv3/core/live2dcubismcore.min.js`   ← relative path, your site
   - `https://cdn.jsdelivr.net/gh/Eikanya/live2dCDN@1.1/live2dv3/framework/live2dcubismframework.js`
   - `post/live2dv3/waifu/waifu-tipsHome.js`       ← relative path, your site
   - `post/live2dv3/loadModelHome.js`              ← relative path, your site; defines the model list
   - then `new loadModel()`
3. Site files involved (`gh-pages` paths; in source most likely `themes/hexo-theme-bamboo/source/...`):
   - `post/live2dv3/core/live2dcubismcore.min.js`: Live2D Cubism Core, (C) 2019 build
   - `post/live2dv3/loadModelHome.js`: has `baseModelPath` and `modelNames`
   - `post/live2dv3/waifu/waifu-tipsHome.js`, `post/live2dv3/waifu/waifu-tips.json`

Current `post/live2dv3/loadModelHome.js` (lines 3–4):
```js
var baseModelPath = "https://cdn.jsdelivr.net/gh/hhdqirui/live2dCDN@0.2/live2dv3/assets/" ;
var modelNames = ['kalangshitade_2'] //['aidang_2', ...];
```

## Facts established (with evidence)

- **Core version is 4.0/4.1.** It exposes `ParentPartIndices` (added in Cubism 4.0), but none of
  `MultiplyColor`/`ScreenColor` (added in 4.2) or any Cubism 5 API. It also contains the constant
  `67108864` (`0x04000000`, the encoding for 4.0.0). I couldn't run it, so this is a static check.
  To confirm, run in the browser console: `Live2DCubismCore.Version.csmGetVersion()` and
  `Live2DCubismCore.Version.csmGetLatestMocVersion()` (expect `3`).
- **moc3 compatibility.** The 5th byte of each `.moc3` file is its version: 1 = Cubism 3.0, 2 = 3.3,
  3 = 4.0, 4 = 4.2, 5 = 5.0. A 4.0 core loads versions ≤ 3. In this repo: v1 = 46, v2 = 129, v3 = 1,
  v4 = 34, v5 = 63.
- **Model format.** Each model is at `live2dv3/assets/<name>/<name>.model3.json`, with `<name>.moc3`,
  `<name>.physics3.json`, `textures/texture_NN.png` and `motions/*.motion3.json`. All 273 were validated:
  every referenced file exists, moc3/PNG headers are valid, and every model has an `idle` motion.
  - Motions are in **named groups** (`idle`, `login`, `home`, `touch_body`, …), not one `""` group like
    the old exports. The current loader loops over every group and matches on file names, so this is fine.
  - The JSON is minified, which doesn't affect parsing. `"Pose": null` / `"DisplayInfo": null` are present
    and ignored by the current framework.
- **Names are case-sensitive on the CDN.** These six have capital letters: `Leigensibao_2`, `Z46_2`,
  `beianpudunII_2`, `lafeiII_3`, `liekexingdunII_2`, `yuekechengII_3`.
- `weineituo_2` was deliberately **kept at the old v2 export**; the new export is v4.

## What to fix, in order

1. **Get the theme source.** Find the local checkout with the customized `hexo-theme-bamboo`, or
   recreate `source/post/live2dv3/` from `gh-pages`. Ideally push the theme fork somewhere and point
   `.gitmodules` at it, so the source stops existing on only one machine.

2. **Point the blog at the new models** (works with the current core, low risk).
   In `post/live2dv3/loadModelHome.js`:
   - `baseModelPath` → `https://cdn.jsdelivr.net/gh/hhdqirui/live2dCDN@0.3/live2dv3/assets/`
   - `modelNames` → any subset of the **compatible list in Appendix A** (exact case).
   - New models may have a different size or framing than `kalangshitade_2`. Check `scale`, `model_x`
     and `model_y` visually on a few.

3. **Fix the widget on non-home pages.** The loader uses relative `post/live2dv3/...` URLs, which only
   resolve on the homepage. On e.g. `/blog/2022/01/31/test/` they 404, and those files don't exist there in
   `gh-pages`. Fix: host your own copy of `loadmodelHome.js` with root-relative URLs (`/blog/post/live2dv3/...`)
   and change the `<script src>` in the theme header to use it. If it should only appear on the
   homepage, keep it there on purpose instead.

4. **Remove** the broken `<script src="../../loadmodelHome.ejs"></script>` from the header layout.

5. **Optional: support the 97 newer models (Appendix B).** This needs a Cubism 5 core:
   - Replace `post/live2dv3/core/live2dcubismcore.min.js` with the one from the Live2D Cubism SDK for
     Web 5 (download from Live2D, subject to their licence).
   - The framework files (`live2dcubismframework.js`, `live2dcubismpixi.js` from `Eikanya/live2dCDN@1.1`)
     are an old community PIXI integration from the Cubism 3 era. They may load v4/v5 models with a newer
     core, since the core's JS API is mostly backward-compatible, but they ignore 4.2+ features (multiply/screen
     colors, newer blend modes). Some skins may render wrong, or the framework may break. Test before shipping.
   - If they need patching, copies are in this repo at `live2dv3/framework/`. Self-host them and load them
     from your own copy of the loader (step 3).
   - A more robust option is to replace the whole PIXI and framework chain with a maintained renderer
     that supports Cubism 5. That's a larger rewrite of the loader.

## How to verify

- Open the homepage, then in DevTools check the Network tab: no 404s for `post/live2dv3/*` or
  `live2dCDN@0.3/*`. Then check `Live2DCubismCore.Version.csmGetVersion()` in the console.
- Temporarily set `modelNames` to one model per moc version: `kalangshitade_2` (v2), `banerwei_3` (v3),
  `aersasi_2` (v4), `aersasi_3` (v5). With the 4.0 core, the first two should render and the last two fail.
- Check a post page as well as the homepage.

## Things not to touch

- Tag `0.2` of this repo: the live blog uses it. jsDelivr tags are immutable, so publish new tags
  (`0.4`, …) for any further model changes.
- This repo's `live2d/` (raw Unity bundles), `ASExport/` and `export/` are local-only and gitignored.
- `live2dv3/assets/names.txt` lists all 273 folder names, including incompatible ones. Don't paste it
  into `modelNames` as-is; use Appendix A.

## Appendix A: 176 models that work with the current core (moc3 v1–v3)

Ready to paste into `modelNames`:

```js
var modelNames = [
  'abeikelongbi_3', 'abeikelongbi_3_hx', 'adaerbote_2', 'adaerbote_3', 'aerbien_3', 'aidang_2',
  'aierdeliqi_4', 'aierdeliqi_5', 'aijier_2', 'aijier_3', 'aijier_3_hx', 'ailunsamuna_2',
  'ailunsamuna_2_hx', 'ailunsamuna_3', 'aimierbeierding_2', 'aimierbeierding_3',
  'aimierbeierding_3_hx', 'aimudeng_2', 'aimudeng_2_hx', 'aisaikesi_4', 'ankeleiqi_2',
  'ankeleiqi_2_hx', 'ankeleiqi_3', 'baerdimo_5', 'baerdimo_6', 'bailong_3', 'banerwei_3',
  'banrenma_2', 'beianpudunII_2', 'beierfasite_2', 'beikaluolaina_2', 'beikaluolaina_2_hx',
  'biaoqiang', 'biaoqiang_3', 'bisimai_2', 'bisimai_2_hx', 'bola_2', 'boyixi_2', 'bulaimodun_2',
  'bulaimodun_4', 'bulaimodun_4_hx', 'bulaimodun_5', 'buleisite_2', 'chaijun_3', 'chaijun_4',
  'chaijun_4_hx', 'chicheng_5', 'chuixue_3', 'chuyue_2', 'dafeng_2', 'dafeng_2_hx', 'dafeng_4',
  'daofeng_4', 'daofeng_5', 'daofeng_5_hx', 'dewenjun_2', 'deyizhi_3', 'dujiaoshou_4',
  'dujiaoshou_6', 'dunkeerke_2', 'edu_3', 'edu_3_hx', 'edu_4', 'fengyun_4', 'geliqiya_2',
  'genaisennao_2', 'guandao_2', 'guangrong_3', 'haiyinlixi_2', 'heitaizi_2', 'hemin_2', 'hemin_3',
  'huangjiafangzhou_3', 'huonululu_3', 'huonululu_5', 'jialisuoniye_3', 'jialisuoniye_3_hx',
  'jialisuoniye_4', 'jianye_2', 'jianye_2_hx', 'jianye_3', 'jianye_4', 'jiluofu_3', 'jinluhao_2',
  'jiuyun_2', 'junhe_4', 'junhe_5', 'kalangshitade_2', 'kalvbudisi_2', 'kelaimengsuo_2',
  'kelifulan_3', 'kelifulan_8', 'kewei_4', 'kubo_2', 'kuersike_2', 'lafei', 'lafeiII_3', 'lafei_4',
  'Leigensibao_2', 'lingbo', 'lingbo_10', 'linuo_3', 'linuo_3_hx', 'lisailiu_2', 'lisailiu_3',
  'longfeng_2', 'longfeng_2_hx', 'longwu_2', 'luoen_4', 'luoma_2', 'lupuleixite_2', 'luyijiushi_2',
  'lvzuofu_2', 'maliluosi_3_doa', 'mingshi', 'mojiaduoer_2', 'nengdai_2', 'nengdai_3', 'ninghai_4',
  'ougen_5', 'ougen_6', 'ougen_6_hx', 'ouruola_4', 'pinghai_4', 'pinghai_6', 'qibolin_2',
  'qiershazhi_2', 'qiye_7', 'qiye_7_hx', 'qiye_9', 'rangbaer_3', 'rangbaer_4', 'shengluyisi_2',
  'shengluyisi_2_hx', 'shengluyisi_3', 'shengluyisi_4', 'shitelasai_2', 'sipeibojue_5',
  'suweiaitongmeng_2', 'taiyuan_2', 'tiancheng_3', 'tianlangxing_3', 'tierbici_2', 'weineituo_2',
  'weixi_2', 'weiyan_2', 'weiyan_4', 'weiyan_4_hx', 'weiyan_6', 'wuerlixi_2', 'wuqi_2', 'xianghe_2',
  'xingdengbao_2', 'xinnong_3', 'xinnong_3_hx', 'xinzexi_3', 'xixuegui_4', 'xuefeng', 'xuefeng_3',
  'xukufu_2', 'xukufu_3', 'xukufu_3_hx', 'yanusi_3', 'yibei_3', 'yichui_2', 'yilishabai_6',
  'yingrui_3', 'yingxianzuo_3', 'yunxian_2', 'z23', 'z23_hx', 'Z46_2', 'z46_3', 'z46_4', 'zhala_2',
  'zhaohe_3'
];
```

## Appendix B: 97 models that need a Cubism 5 core (moc3 v4/v5)

v4 (Cubism 4.2):

```
aersasi_2, aijier_4, bisimai_4, buleisite_3, chaijun_5, dafeng_3, dafeng_6, dulianglai_2, 
feiteliedadi_3, fulici_2, guanghui_7, jianwu_2, jian_3, junzhu_5, lafeier_2, meiyinci_3, 
mojiaduoer_3, nabulesi_2, naximofu_2, pizibao_2, qianwei_2, qisheng_2, rangbaer_5, shengluyisi_5, 
sitelasibao_2, sitelasibao_2_hx, tiancheng_cv_2, tianlangxing_5, weizhang_3, wuerlixi_3, wuzang_3, 
xiafei_4, xinnong_4, xinnong_5
```

v5 (Cubism 5.0):

```
aersasi_3, ankeleiqi_4, anninvwang_2, antu_2, aogusite_4, baifeng_2, baifeng_3, baiyanjuren_4, 
beilaosenlin_2, benningdun_2, bunao_3, chaijun_6, dafeng_7, feiteliedadi_4, feiteliekaer_3, 
feiteliekaer_4, gangyishawa_3, gaoxiong_7, gezi_2, guandao_3, guanghui_9, hailunna_4, jinjiang_2, 
jinluhao_3, jinshi_2, kebensi_2, kewei_6, liekexingdunII_2, luyijiushi_4, masaina_2, meikelunbao_2, 
mingji_2, mojiaduoer_4, moluotuofu_2, nabulesi_3, ougen_8, pulimaosi_3, qianjian_2, qiye_10, 
sailimiye_2, sebao_2, shi_2, shi_3, shuixinghao_2, siwanshi_3, suweiaitongmeng_3, telafaerjia_2, 
tiancheng_cv_3, u2501_2, wuqi_3, wuqi_3_hx, wuzang_4, xingdengbao_3, xinnong_6, xinzexi_5, 
yanusi_7, yuanchou_3, yuekechengII_3, yunxian_3, z13_2, zengkehaijunshangjiang_2, zhangwu_2, 
zhenzhuhao_2
```
