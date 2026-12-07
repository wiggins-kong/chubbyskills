# 抖音采集环境准备

从包含 `scripts/bootstrap.py` 和 `requirements.txt` 的抖音技能目录运行下面的命令。合并版的抖音技能目录是 `douyin-transcribe/`。也可以从当前工作目录使用脚本和依赖文件的绝对路径。选定 Python 后，检查、安装和采集都使用同一个可执行文件，包括最后运行合并版的 `tools/chubby_ingest.py`。下面的 `python` 代表这个可执行文件。

## 1. 检查抓取环境并确认作品类型

1. 运行 `python scripts/bootstrap.py`，逐项确认 Python 3.9+、`websocket-client` 和 Edge/Chrome/Chromium 109+。浏览器已安装但找不到时，在当前进程环境设置 `BROWSER_BIN`。缺少浏览器时按自检输出选择当前系统的安装方式，安装后重新检查。
2. 缺少 Python 包时，复用技能专用的虚拟环境，必要时用 `python -m venv <技能的虚拟环境路径>` 创建一个。切换到该环境的 Python 后先重跑自检。仍缺 `websocket-client` 时，运行 `python scripts/bootstrap.py --install`，然后确认 `python -c "import websocket"` 成功。
3. 从 `/video/`、`/note/`、`/slides/` 或明确的分享文案判断作品类型。短链类型不明时，先运行 `python scripts/bootstrap.py --probe "<原链接或分享文案>"`，读取作品信息并判断类型。这一步只查询作品信息。确认是图文后，抓取依赖齐全即可开始采集。自检中的 FFmpeg 和 FunASR 项只用于视频，即使缺项改变了自检退出码，也以实际需要的检查项为准。

## 2. 下载视频前验证转录环境

1. 确认 `curl` 和 `ffmpeg` 可从采集进程的 `PATH` 找到并运行。在 Windows PowerShell 中用 `curl.exe --version` 检查 `curl`。系统工具缺失时，使用当前系统可用且有权限执行的安装方式，再确认采集进程能找到它们。
2. 用选定的 Python 检查转录实际需要的导入。`bootstrap.py` 返回 0 仍可能缺少 FunASR，以这条导入检查为准。

   ```bash
   python -c "import modelscope, torch, torchaudio; from funasr import AutoModel; from funasr.utils.postprocess_utils import rich_transcription_postprocess"
   ```

3. 如果缺包，在技能专用虚拟环境里安装，保留仓库 `setup.sh` 使用的 `transformers` 最低版本要求。

   ```bash
   python -m pip install -r requirements.txt "transformers>=4.40"
   ```

   虚拟环境没有 pip 时，改用 `uv pip install --python "<虚拟环境 Python 的路径>" -r requirements.txt "transformers>=4.40"`。
   安装后重新验证导入。遇到包版本、wheel 或 DLL 不兼容时，根据实际错误选择兼容的 Python 或包版本，在虚拟环境里修复后复检。

## 3. 继续原任务

检查通过后，用这个 Python 运行原采集命令。保留原链接或分享文案、输出路径、摘要和入库选项。若此前已因缺依赖失败，补齐后重跑原命令。确认实际生成了所需的 Markdown，要求入库时确认目标库中的文件已写入。

工具权限、系统安装或网络使修复无法继续时，告诉用户执行到哪一步、具体缺项或报错，以及接下来需要用户完成的操作。
