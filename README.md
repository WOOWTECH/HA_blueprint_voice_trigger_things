# 語音指令觸發多場景 / 多腳本 Blueprint

透過 Home Assistant 的 Conversation 平台，使用語音指令批次啟動 Scene 與 Script。

## 功能概述

- **多語音指令支援**：可設定多個觸發語句，一行一個
- **統一目標選擇**：Scene 和 Script 合併為單一選擇器，可同時選取
- **時間條件**：限制自動化執行的時間範圍與星期
- **全域條件**：支援任意額外條件設定

## 安裝方式

### 方法一：手動安裝

1. 複製 `voice_trigger_things.yaml` 至 Home Assistant 的 `/config/blueprints/automation/woowtech` 目錄
2. 重新載入自動化或重啟 Home Assistant

### 方法二：透過 URL 匯入

1. 前往 **設定** > **自動化與場景** > **藍圖**
2. 點擊 **匯入藍圖**
3. 輸入藍圖 URL： https://github.com/WOOWTECH/HA_blueprint_voice_trigger_things/blob/main/voice_trigger_things.yaml

## 使用說明

### 語音指令設定

在「語音指令」區塊輸入要觸發的句子，每行一個：

```
派對模式
開啟派對
Party time
```

### 目標選擇

在「目標執行」區塊選擇要執行的 Scene 和/或 Script：

- 支援多選
- Scene 和 Script 可混合選擇
- 系統會使用 `homeassistant.turn_on` 統一執行

### 時間條件（選填）

設定自動化生效的時間範圍：

- **開始時間**：預設 00:00:00
- **結束時間**：預設 23:59:59
- **生效星期**：預設全部星期

### 全域條件（選填）

可新增任意條件，例如：
- 特定裝置狀態
- 特定感應器數值
- 模板條件

## 範例設定

### 範例一：派對模式

```yaml
語音指令:
  - 派對模式
  - 開趴

目標:
  - scene.party_lights
  - script.party_music

時間條件:
  開始: 18:00:00
  結束: 23:59:59
  星期: [fri, sat]
```

### 範例二：早安模式

```yaml
語音指令:
  - 早安
  - Good morning

目標:
  - scene.morning_lights
  - script.morning_routine

時間條件:
  開始: 05:00:00
  結束: 10:00:00
```

## 常見問題

### Q: 語音指令沒有反應？

1. 確認 Conversation 整合已啟用
2. 檢查語音指令是否完全匹配（區分大小寫）
3. 確認時間條件是否符合當前時間

### Q: 可以同時執行 Scene 和 Script 嗎？

可以。系統使用 `homeassistant.turn_on` 服務，支援同時處理 Scene 和 Script 實體。

### Q: 如何新增更多語音指令？

在語音指令欄位換行輸入即可，不限數量。

### Q: 時間條件如何設定跨日範圍？

目前不支援跨日範圍（如 22:00 到 06:00）。建議建立兩個自動化分別處理。

## 技術細節

- **觸發平台**：conversation
- **執行服務**：homeassistant.turn_on
- **執行模式**：single（同時只執行一次）

## 版本資訊

- **作者**：WOOW TECH CO., LTD. - Matt
- **適用版本**：Home Assistant 2024.1+
