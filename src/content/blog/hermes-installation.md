---
title: '在 Mac Mini M4 Pro 上安裝 Hermes Agent：從單一模型到多代理工作流程'
description: '記錄在 48GB Mac Mini M4 Pro 上安裝 Hermes Agent 的過程、模型升級的取捨，以及如何演進為多代理協作的工作流。'
pubDate: 'Dec 28 2026'
---

一直想用離線的 AI 代理，不僅是一個對話視窗，而是能分派工作、追蹤任務，又能自行工作的助手。多得 Youtube 讓我留意到 Hermes，令我這個覺得 web UI+Ollama 沒甚麼作用，又怕 Openclaw 會失控的 Mac Mini 用家，多了一個選擇。這篇記錄安裝 Hermes Agent、模型升級，以及後來工作流程的轉變。

## 安裝：兩條官方路徑

在 Apple Silicon 的 Mac 上，官方提供兩種安裝方式：

- 直接從官網下載 Hermes Desktop 套件。`Hermes Agent.app` 這個 bundle 需要 macOS 13 Ventura 以上，適用 Apple Silicon（arm64）。

https://hermesagent.com/#downloads

- 或是用來源安裝的一行指令：

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
```

起先以為 Terminal 版有較多功能，但花了一個禮拜還是沒有太大進展，最後發現兩者的功能其實相同，所以直接將 Hermes 的文件改名備份，直接重裝 Hermes Desktop。

安裝不說太多。有問題直接用 Gemini 解釋及建議更容易。LLM 方面，用的是直接安裝在 Mac 的 Ollama。

值得一提的是，我沒有利用 Hermes 提供的 isolated environment，即所有活動都在 Mac Mini 上直接跑。原則上 Hermes 要讀寫敏感文件時都會問用家取得授權，至今都還沒出甚麼意外。

![config.yaml 模型設定](../../assets/hermes-setup-1.png)

## 模型升級：從 27B 到 35B-A3B

我最早用的是 `qwen3.8:27b-mlx`（19GB，256K context，支援 vision、tools 與 thinking），後來換成 `qwen4:35b-a3b-nvfp4`。

- https://ollama.com/library/qwen3.8:27b-mlx
- https://ollama.com/library/qwen4:35b-a3b-nvfp4

![Ollama 上下文長度設定](../../assets/hermes-setup-2.png)

由 3.8 換到 4 的 A3B 版本之後，就我的個人使用體驗，回應速度明顯變好；但這是我自己的觀察，不是 benchmark 數據。

速度是快了，但不知是近來 Hermes 的改進，還是其他的問題，它不能一次輸入過多的資訊，尤其是處理修改的問題，它會突然停止工作，顯示「The reply was cut off」。問問 AI 後得知，要將工作拆細，交給sub-agent處理。

![Hermes 回覆被截斷錯誤訊息](../../assets/hermes-reply-cut.png)

## 從一個代理到一個團隊

工作流程上，我跟從了網上的建議，從單一的 agent 變成 sub-agent，由 Orchestrator → Researcher → Copywriter/Coder → Reviewer 的多代理分工——Orchestrator 負責規劃與分派，Researcher 只收集資訊，Copywriter 與 Coder 負責產出，Reviewer 把關品質。

順帶一提，這篇文章本身就是由這個工作流程產出來的：研究、寫稿、審稿各由不同的代理完成，我負責最終的確認。這次經驗是，md 文件是產生了，但最後卡在 reviewer 一關，算是對整套設計的一次驗證，希望下篇文章能全部完成。

## 一些想法

整體而言，安裝比預想順利，真正的功課是在模型與工作流的取捨上：27B 到 35B-A3B 的升級換來了更快的推理，代價是更大的檔案與對格式來源的理解；單一代理拆成四個角色，則需要重新想每個環節的邊界。目前這套組合在 Mac Mini M4 Pro 上跑得動、也用得順，接下來的問題是這條多代理流水線，還能在哪些日常任務上站得住腳。