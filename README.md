# Product Motion Lite — 2 Photos to AI Product Video | ComfyUI LTX 2.5

**V1.0 · Free ComfyUI workflow · Local GPU · No cloud inference**

Generate a short camera move from two compatible photos of the same product. The included demo starts with a full side view of a stationary car, moves closer around the same front corner, and finishes toward the supplied front three-quarter (45°) reference.

[繁體中文安裝說明](#繁體中文安裝說明) · [Four-photo Pro workflow on Gumroad](https://melodic2837.gumroad.com/l/comfyui-ltx-product-video)

## Included reference photos

| 01 · Full side profile | 02 · Front three-quarter (45°) |
| --- | --- |
| ![Side profile, full stationary car](input/ProductMotionLite_01.png) | ![Front three-quarter view of the same car](input/ProductMotionLite_02.png) |

These two AI-generated illustrations are sample inputs, not real car photography or a guarantee of the generated result.
## Demo — AI Generated Camera Motion


https://github.com/user-attachments/assets/61ceea3f-24ff-429e-879d-c105db3af3b3


## What Lite does

- One image-conditioned AI camera move, using the first and last photo as guides.
- Default generation: 1280 × 704 landscape, 24 fps, approximately 3.88 seconds (93 target output frames), silent video.
- Local ComfyUI generation: no cloud inference or paid API required after setup.
- Editable motion prompt and reference images.
- No automatic multi-angle route planning, four-photo animation, multi-shot joining, or exact original-photo freeze ending.

**Tested by the creator:** V1.0 uses the tested two-photo car configuration. AI results and hardware compatibility can vary; render and inspect before commercial delivery.

## Requirements

A working, recent ComfyUI installation with core LTX/video nodes and subgraphs, sufficient GPU and system memory, and about 44 GB of model downloads plus room for cache/output. LTX 2.5 22B is demanding; an 8 GB GPU is not guaranteed to work on every setup. This is a workflow file, not a standalone executable. No model weights are included.

1. [Install or update ComfyUI](https://docs.comfy.org/).
2. Obtain the five model files below from their publishers, according to their access conditions and licenses. LTX model files may require signing into Hugging Face and accepting the applicable license. Use the exact filenames.
3. Place them in the actual model folders of the running ComfyUI installation (Desktop and Portable paths can differ), then restart or refresh ComfyUI.

| Model file | Folder under `ComfyUI/models/` |
| --- | --- |
| [ltx-2.5-22b-distilled-transformer-comfy-int8-convrot.safetensors](https://huggingface.co/Lightricks/LTX-2.5/tree/main/diffusion_models) | `diffusion_models/` |
| [gemma4-12b-with-proj-ltx-2.5-comfy-int8-convrot.safetensors](https://huggingface.co/Lightricks/LTX-2.5/tree/main/text_encoders) | `text_encoders/` |
| [ltx-2.5-video-vae-bf16.safetensors](https://huggingface.co/Lightricks/LTX-2.5/tree/main/vae) | `vae/` |
| [ltx-2.5-audio-vae-bf16.safetensors](https://huggingface.co/Lightricks/LTX-2.5/tree/main/vae) | `vae/` |
| [gemma4_e2b_it_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/gemma-4/tree/main/text_encoders) | `text_encoders/` |

All five are referenced by the graph. Prompt enhancement is disabled by default. Audio conditioning is part of the model graph, but the exported video is silent.

## Download and quick start

1. Click **Code → Download ZIP** at the top of this GitHub repository, then extract it (or clone the repository).
2. Copy the two PNGs from `input/` into the **input directory of your running ComfyUI installation**.
3. Drag [ProductMotionLite.json](ProductMotionLite.json) onto the ComfyUI canvas.
4. Verify that **01 | Start photo** is the full side view and **02 | End photo** is the front 45° view. Reselect/upload them if blank.
5. Keep the default size, duration, seed, model selections and prompt. Click **Queue / Run**.
6. Look for the new video in `ComfyUI/output/video/ProductMotionLite/`, with filename prefix `FINAL_Lite`. Your ComfyUI output folder may be configured elsewhere.

## Use your own photos

- Choose two nearby viewpoints of **the same product**, on a clean, consistent studio background.
- Keep lighting, product identity, framing and scale consistent. Avoid unrelated viewpoints, obstructed subjects or clutter.
- For another subject, edit the motion prompt in **03 | Generate short product video**. Remove car-specific terms and describe a short camera move that matches your references. For the first render, keep the other settings unchanged.
- The model generates new imagery rather than reconstructing exact 3D geometry. Inspect shape, colors, markings and motion before using the output commercially. The final frame is AI-guided, not an exact copy of photo 02.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Red or missing nodes | Update ComfyUI to a version with the required core LTX, video and subgraph nodes. |
| Missing model | Verify exact filenames/folders, then restart or refresh the model list. |
| Blank photo | Use the input folder of the running installation or upload/reselect the PNG in its Load Image node. |
| Out of memory | Close other GPU-heavy applications, check GPU/RAM, and review ComfyUI memory settings. Try lower compatible resolution if needed. |
| Wrong angle or changed details | Use nearby consistent views, shorten the requested arc, adjust prompt or seed and inspect a new render. |
| No movie | Check the ComfyUI queue/error log and look in the configured output directory. |

## Lite vs. Pro

| | Lite (free) | Pro (paid) |
| --- | --- | --- |
| Reference photos | 2 | 4 |
| Default motion | One guided camera move | Multiple connected AI camera moves |
| Route | Side → front 45° sample | Dedicated car route and generic product template |
| Ending | AI-guided last frame | Exact final-photo ending in the car workflow; flexible AI ending in the generic workflow |
| Local operation | Yes | Yes |

**Want the full four-view product showcase?** [Get the Pro edition on Gumroad](https://melodic2837.gumroad.com/l/comfyui-ltx-product-video).

## Credits and terms

This project is not affiliated with or endorsed by ComfyUI or Lightricks. Free download/use of the Lite configuration does not include any model, GPU, software or third-party content license. See [third-party notices](licenses/THIRD_PARTY_NOTICES.md) and the [MIT template notice](licenses/LICENSE_Comfy_Workflow_Templates_MIT.txt). Follow the applicable model and software terms and use images you have permission to use. The paid Pro workflow is not included here.

---

## 繁體中文安裝說明

[Gumroad 四圖完整版](https://melodic2837.gumroad.com/l/comfyui-ltx-product-video)

這是免費的 ComfyUI LTX 2.5 工作流，不是獨立軟體。預設從完整車側面出發，向同一側的車頭前 45° 靠近，約 3.88 秒、1280×704、24 FPS、無聲影片。兩張圖都是 AI 生圖範例。


### 安裝與第一次測試

1. 使用你原本能執行 V2.5 的 ComfyUI 和模型。不用重新下載已安裝的相同模型。若是全新安裝，先依照 [上方模型檔案表](#requirements) 下載五個指定檔案，約 44 GB。模型可能需要登入 Hugging Face 及接受授權條款。
2. 在 GitHub 頁面點 Code → Download ZIP，下載後解壓縮整份 ZIP。
3. 把 `input/` 內兩張 PNG 複製到目前正在執行的 ComfyUI 的 input 資料夾。
4. 開啟 ComfyUI，將 `ProductMotionLite.json` 拖入畫布。
5. 確認 01 是側面全車、02 是前 45°；若空白請重新選圖。
6. 第一次先保留預設 prompt、尺寸、種子、時間與模型，按 Queue / Run。
7. 完成後到 ComfyUI 的 output/video/ProductMotionLite/ 找 `FINAL_Lite` 開頭的影片。

### 確認運鏡
- 由側面向同側前方 45° 拉近。
- 車體不轉動，輪胎不自行轉動，車頭、車身、車輪比例應維持一致。
- 注意運鏡是否順暢、最後角度是否接近前 45°、車體是否變形；免費版只由 AI 尾幀引導，不包含直接貼上原照片的精確收尾。
- 預設產出為 93 個輸出影格（約 3.88 秒）；實際以 ComfyUI 輸出為準。
- 如要套用其他商品，請選擇乾淨背景、相近角度的同一個商品，並在 03 運鏡節點內修改英文 prompt，刪除汽車相關詞句。

### 常見問題
- 模型找不到：確認模型名稱及路徑，重開 ComfyUI 或重新整理模型清單。
- 節點缺少：更新 ComfyUI 至支援 LTX、影片及子圖功能的版本。
- 顯示記憶體不足：關閉其他 GPU 程式，檢查 VRAM、RAM 及 ComfyUI 的記憶體設定。8GB GPU 不保證在每台電腦都能成功運作。
- 畫面跑錯：確認照片角度及拍攝方向一致，嘗試修改 prompt 或種子。
- 無法找到影片：查看排隊結果與錯誤訊息，並確認實際 output 資料夾。

V1.0 已由作者確認兩圖運鏡測試成功。AI 生成結果及不同硬體的相容性仍可能有所差異，不保證每次都完全一致。第三方授權與來源請見 [licenses/](licenses/)。

**想要四圖連續運鏡、汽車版精確收尾及通用商品模式？** [Gumroad 完整版](https://melodic2837.gumroad.com/l/comfyui-ltx-product-video)
