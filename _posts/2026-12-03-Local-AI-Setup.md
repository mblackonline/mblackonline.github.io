---
layout: post
title: "How I Set Up Local AI on a Dell T5810 with Two RTX 3060s"
date: 2026-12-03 20:50:00 -0500
categories: guide local-ai ai
pin: false
tags: homelab linux ubuntu dell-t5810 rtx-3060 vscode twinny
image:
  path: /assets/img/posts/psu-board.jpg
  alt: Power distribution board inside a Dell Precision T5810
  lqip: data:image/jpeg;base64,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UkRGIHhtbG5zOnJkZj0iaHR0cDovL3d3dy53My5vcmcvMTk5OS8wMi8yMi1yZGYtc3ludGF4LW5zIyI+IDxyZGY6RGVzY3JpcHRpb24gcmRmOmFib3V0PSIiIHhtbG5zOnhtcE1NPSJodHRwOi8vbnMuYWRvYmUuY29tL3hhcC8xLjAvbW0vIiB4bWxuczpzdEV2dD0iaHR0cDovL25zLmFkb2JlLmNvbS94YXAvMS4wL3NUeXBlL1Jlc291cmNlRXZlbnQjIiB4bWxuczpkYz0iaHR0cDovL3B1cmwub3JnL2RjL2VsZW1lbnRzLzEuMS8iIHhtbG5zOkdJTVA9Imh0dHA6Ly93d3cuZ2ltcC5vcmcveG1wLyIgeG1sbnM6eG1wPSJodHRwOi8vbnMuYWRvYmUuY29tL3hhcC8xLjAvIiB4bXBNTTpEb2N1bWVudElEPSJnaW1wOmRvY2lkOmdpbXA6Y2M1MmViMzAtZGQ1MS00MTA2LTlkMDAtYmRlZjFlNTI5MjZjIiB4bXBNTTpJbnN0YW5jZUlEPSJ4bXAuaWlkOjZiOTZlYTY2LWM5YzgtNDlmMC05MzEzLWVjNGQ3YzM1NTNkYyIgeG1wTU06T3JpZ2luYWxEb2N1bWVudElEPSJ4bXAuZGlkOjE5MDdiODkyLTgxYzUtNDc1Mi1hMmQ4LTVjZDAxN2FiMWNlMiIgZGM6Rm9ybWF0PSJpbWFnZS9qcGVnIiBHSU1QOkFQST0iMi4wIiBHSU1QOlBsYXRmb3JtPSJXaW5kb3dzIiBHSU1QOlRpbWVTdGFtcD0iMTc5NjM1NTIzODQ2Mjg0MyIgR0lNUDpWZXJzaW9uPSIyLjEwLjI4IiB4bXA6Q3JlYXRvclRvb2w9IkdJTVAgMi4xMCI+IDx4bXBNTTpIaXN0b3J5PiA8cmRmOlNlcT4gPHJkZjpsaSBzdEV2dDphY3Rpb249InNhdmVkIiBzdEV2dDpjaGFuZ2VkPSIvIiBzdEV2dDppbnN0YW5jZUlEPSJ4bXAuaWlkOmU0YjhhYWI4LTM0M2YtNDI2MC04ZGY1LWViOTIxODE1NDFiZCIgc3RFdnQ6c29mdHdhcmVBZ2VudD0iR2ltcCAyLjEwIChXaW5kb3dzKSIgc3RFdnQ6d2hlbj0iMjAyNi0xMi0wM1QyMjozMzo1OCIvPiA8L3JkZjpTZXE+IDwveG1wTU06SGlzdG9yeT4gPC9yZGY6RGVzY3JpcHRpb24+IDwvcmRmOlJERj4gPC94OnhtcG1ldGE+ICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgPD94cGFja2V0IGVuZD0idyI/Pv/iAhhJQ0NfUFJPRklMRQABAQAAAggAAAAABDAAAG1udHJSR0IgWFlaIAfgAAEAAQAAAAAAAGFjc3AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABAAD21gABAAAAANMtAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAACWRlc2MAAADwAAAAZHJYWVoAAAFUAAAAFGdYWVoAAAFoAAAAFGJYWVoAAAF8AAAAFHd0cHQAAAGQAAAAFHJUUkMAAAGkAAAAKGdUUkMAAAGkAAAAKGJUUkMAAAGkAAAAKGNwcnQAAAHMAAAAPG1sdWMAAAAAAAAAAQAAAAxlblVTAAAARgAAABwARABpAHMAcABsAGEAeQAgAFAAMwAgAEcAYQBtAHUAdAAgAHcAaQB0AGgAIABzAFIARwBCACAAVAByAGEAbgBzAGYAZQByAABYWVogAAAAAAAAg9wAAD29////u1hZWiAAAAAAAABKvQAAsTYAAAq5WFlaIAAAAAAAACg9AAARDAAAyNhYWVogAAAAAAAA9tYAAQAAAADTLXBhcmEAAAAAAAQAAAACZmYAAPKnAAANWQAAE9AAAApbAAAAAAAAAABtbHVjAAAAAAAAAAEAAAAMZW5VUwAAACAAAAAcAEcAbwBvAGcAbABlACAASQBuAGMALgAgADIAMAAxADb/2wBDAAEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQH/2wBDAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQEBAQH/wgARCAAIABADAREAAhEBAxEB/8QAFQABAQAAAAAAAAAAAAAAAAAABgf/xAAVAQEBAAAAAAAAAAAAAAAAAAADBP/aAAwDAQACEAMQAAABbRpTgD//xAAXEAEBAQEAAAAAAAAAAAAAAAAEBQMG/9oACAEBAAEFAq+fRKwkKqHN/8QAIREAAgEDAwUAAAAAAAAAAAAAAQIDBBESABNhISJBQvD/2gAIAQMBAT8BimaK6ehPVfBPP3I1VmnqFyooWU5l5E3nVJGVldCkgXNC7r3xMSgF7HbOOv/EACMRAAICAQIGAwAAAAAAAAAAAAIDAQQSBRQABhETITFRcYH/2gAIAQIBAT8Bs11vjKCkHCPQWR7H89THzEx5j6ieOXLVwSx1jUAsqABTXcFFDzQlncrsF4ZBWtAtBZ1LApr3JHCXI3A7hv8A/8QAHRAAAwEAAwEBAQAAAAAAAAAAAgMEBQERExIUFf/aAAgBAQAGPwJjYksohy7rM+/Lbm1Zo7k+a9kvuc7gXaBtWHFC+Q8+jYQcq+h+AYjPyf42RHC2+Nh192vO/hb/ABrAS56bG1X5ykpJXkhMzZ+k0+Kf/8QAFxABAQEBAAAAAAAAAAAAAAAAAQAhEf/aAAgBAQABPyHuI4QRYxX6ElCbGyBJ7D5oCp//2gAMAwEAAgADAAAAEKv/xAAYEQEBAAMAAAAAAAAAAAAAAAABEQAhQf/aAAgBAwEBPxBahE7mADlYQURJQcdqNR0LU0dhSx//xAAXEQEBAQEAAAAAAAAAAAAAAAABEQAx/9oACAECAQE/EAtkMResuxW5WKJBJIu0DiHpEOHX/8QAFhABAQEAAAAAAAAAAAAAAAAAABEB/9oACAEBAAE/EMeROzbZyijNuMqZcmIsWxEf/9k=
---


I wanted to learn how to deploy and tune local AI models, then use them to help me write and review code for my projects. I’d held off because of hardware costs until I saw a YouTube video about putting two RTX 3060s in an older Dell Precision T5810. The build looked affordable enough to try, so I picked up the workstation on eBay.

A couple of weeks in, I have both cards running and I'm using the Dell for local AI. Here’s what I bought and how I got it working.

## What I bought

These were the best prices I found while shopping for this build, rounded to the nearest dollar to give you an idea of what I spent. The workstation, graphics cards, and replacement power supply were all used. What you pay will depend on when you shop and what’s available.

| Item | Price I paid |
| --- | ---: |
| Dell Precision T5810 with 64 GB DDR4 RAM and 512 GB storage | $473 |
| Two EVGA GeForce RTX 3060 XC 12 GB graphics cards (12G-P5-3657-KR) | $769 for the pair |
| Dell K61PK / H825EF-02 825 W 80 Plus Gold power supply, Grade B | $93 |
| Sabrent EC-PCIE M.2 NVMe PCIe adapter with aluminum heatsink | $18 |
| Patriot P400 Lite 1 TB M.2 NVMe SSD (P400LP1KGM28H) | $150 |
| COMeap BX0019-1170X Dell 8-pin to dual 6+2-pin PCIe power cable | $12 |
| MODDIY T7810-10P-D8PCIE Dell 10-pin to dual 8-pin PCIe power cable (CO973) | $20 |
| **Total** | **$1,535** |

### The finished setup

- **System.** Ubuntu 26.04 Desktop on an Intel Xeon E5-2683 v4 with 64 GB of DDR4 RAM.
- **Storage.** I used a Sabrent adapter to install a 1 TB Patriot NVMe SSD in one of the PCIe slots.
- **Graphics.** I installed the two RTX 3060s in PCIe slots 2 and 4. Each card has 12 GB of VRAM, for 24 GB across both cards.

## How I powered both GPUs

My T5810 came with a 685 W power supply and a Dell M6NP2 power distribution board. The original graphics cable had two 6-pin plugs, and each RTX 3060 needed an 8-pin plug.

I upgraded to the 825 W Dell power supply for extra headroom with both GPUs. I’d also read a report from another T5810 owner that the 825 W unit puts the two connectors I use for GPU power on separate 12 V rails. [T5810 owner’s report](https://www.reddit.com/r/homelab/comments/11eug9v/comment/jah9nx7/)

I kept the original power distribution board and used a separate connector for each card.

- **`POWER_VGA1` (black, 8-pin).** I used a [COMeap 6+2-pin cable](https://www.amazon.com/dp/B07HCYDK5K?lv) for the first RTX 3060.
- **`POWER_CPU2` (white, 10-pin).** I used a [MODDIY 10-pin to dual 8-pin cable](https://www.moddiy.com/products/6783/10-Pin-to-Dual-8-GPU-PCIE-Power-Cable-for-Dell-Precision-T7810.html) for the other RTX 3060. MODDIY lists this cable for the Dell T7810, but it is working fine on the M6NP2 board in my Dell T5810.

If you're shopping for a similar setup, check the part number on your distribution board and verify the cable wiring for that connector. The shape of the plug alone only tells you whether it fits.

## How I use it with VS Code

With both cards running, I could put the Dell to work on my software projects. I use Twinny as my AI coding harness in VS Code. It sends my requests to a model server running on the Dell, where I use llama.cpp, Strata, or PolyStrata depending on the model. I’ve also connected the Docker MCP Toolkit to Twinny, giving my local AI model access to additional tools and expanding what it can do. [Twinny documentation](https://docs.twinny.dev/getting-started/introduction/)

### Why I use Remote SSH

When I launched a model from a terminal on the Ubuntu desktop over RDP, I saw about **45 W of extra power draw** on the warmer RTX 3060. I switched to VS Code Remote SSH so I could start the models from VS Code’s terminal and avoid that extra GPU load. [VS Code Remote SSH documentation](https://code.visualstudio.com/docs/remote/ssh)

### Starting a model and connecting Twinny

From the Remote SSH terminal, I use separate launcher scripts to switch models without entering their settings every time. Each script starts a local server on the Dell. Here’s what I’ve been running.

- **llama.cpp.** Arete 27B.
- **Strata.** Inkling 2 Mini.
- **PolyStrata.** Inkling 2 Mini, Flint 40B, and Tiel Coder 35B.

In Twinny, I add a chat provider using the address and port from the server’s startup message. I use the **OpenAI-compatible server** preset for Inkling on PolyStrata. Once the provider is saved, I select it whenever I start that model. [Twinny’s local provider documentation](https://docs.twinny.dev/providers/other-local-servers/)

## Putting more work on the cooler card

GPU 0 had less room for airflow and still tended to run warmer after I switched to Remote SSH.

Before tuning the cards, I saw temperatures around **92°C**. I capped GPU 0 at **100 W** and GPU 1 at **110 W**, and the warmer card still averaged about **82°C under load** in llama.cpp. So I shifted more of the model work to the cooler GPU 1 and raised its cap to **120 W**. GPU 0 is still capped at **100 W** and typically runs around **75–78°C under load** now.

### Setting the GPU power limits

In a Bash terminal on the Ubuntu workstation, run this to check which index and UUID belong to each card.

```bash
nvidia-smi --query-gpu=index,uuid,pci.bus_id,power.limit --format=csv
```

Check your own card order first, then run the power-limit commands in the same Ubuntu Bash terminal. These are the indexes and limits for my two cards.

```bash
sudo nvidia-smi -i 0 -pl 100
sudo nvidia-smi -i 1 -pl 120
nvidia-smi --query-gpu=index,power.limit --format=csv
```

To apply the limits at boot, my systemd service identifies the cards by UUID instead of GPU index. [NVIDIA’s `nvidia-smi` documentation](https://docs.nvidia.com/deploy/nvidia-smi/index.html)

### How I split the work

**Arete 27B in llama.cpp.** My Bash launcher sets the GPU order and defaults to a **46/54 split**, giving GPU 1 the larger share. The launcher passes `--device CUDA0,CUDA1 --split-mode layer` to `llama-server`. [llama.cpp multi-GPU guide](https://github.com/ggml-org/llama.cpp/blob/master/docs/multi-gpu.md)

```bash
export CUDA_DEVICE_ORDER=PCI_BUS_ID
export CUDA_VISIBLE_DEVICES=0,1
export LLAMA_ARG_TENSOR_SPLIT="${LLAMA_ARG_TENSOR_SPLIT:-46,54}"
```

**Inkling 2 Mini in PolyStrata.** In this excerpt from my JSON config, `[1, 0]` puts GPU 1 first and `18` is the layer where GPU 0 takes over. [PolyStrata’s Inkling documentation](https://github.com/simplexai-labs/PolyStrata/blob/main/docs/models/inkling.md)

```json
{
  "gpu": [1, 0],
  "gpu_order": "as_given",
  "layer_split": 18
}
```

Both launchers use a **98,304-token** context window. Inkling’s image processing runs on the CPU.

### What I measured

I watched both cards in `nvidia-smi` during an Arete test with about **89,000 input tokens**.

- **GPU 0** peaked at **78°C**.
- **GPU 1** peaked at **63°C** and had as little as **743 MiB of free VRAM**.

Watching the available VRAM helped me see how much room I had to increase the context window.

## How fast the models ran

Alongside temperature and memory use, I wanted to see how quickly each model could generate a reply. Here’s what I saw on my two RTX 3060s in the runs I saved.

| Model | Runtime | Approx. generation speed (tokens/sec) |
| --- | --- | ---: |
| Arete 27B | llama.cpp | 17 |
| Inkling 2 Mini | PolyStrata | 44 |
| Flint 40B-A2.5B | PolyStrata | 77 |
| Tiel Coder 35B-A3B | PolyStrata | 130 |

These are the speeds I saw after the model finished reading the prompt. The runs used different prompts and context lengths.

Putting this build together gave me a way to use local AI in my own projects and keep refining the setup as I try new models.

## Getting a similar setup running

1. **Check that Ubuntu sees both cards.** After installing the NVIDIA driver, run this in a Bash terminal on the Ubuntu workstation.

   ```bash
   nvidia-smi
   ```

   Confirm that both GPUs are listed.
2. **Pick one model and start its server.** Use an engine that supports the model you want to run. Start with a modest context window and confirm the model loads across both cards. [llama.cpp server guide](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md) · [Strata](https://github.com/Niko1221/Strata) · [PolyStrata](https://github.com/simplexai-labs/PolyStrata)
3. **Connect Twinny.** Open your project in the VS Code Remote SSH window. In Twinny, add a chat provider using the model server’s address and the configured model name. Send a short message to confirm you get a reply. [Twinny provider guide](https://docs.twinny.dev/providers/overview/)
4. **Try a longer prompt while watching both cards.** Run this in a second Bash terminal on the Ubuntu workstation while the model is working.

   ```bash
   watch -n 1 nvidia-smi
   ```

   Check how much VRAM each card is using and how warm it gets. Once your first model is working, you can use the same process to try another one or tune the context and GPU split.

A couple of weeks in, I’m enjoying local AI in VS Code and still seeing what it can handle. If you’ve built something similar, I’d like to hear what you’re running and what’s worked well for you. [Connect with me on LinkedIn](https://www.linkedin.com/in/matthewblack/).

**Disclaimer:** AI tools assisted with research and editing. I reviewed and revised the content, but errors or oversimplifications may remain. Verify important details against the linked references and official documentation.

---

## Links

- [Connect with me on LinkedIn](https://www.linkedin.com/in/matthewblack/)
- [Collaborate on GitHub](https://github.com/mblackonline)
