# Claude Code Statusline セットアップ手順

Claude Code の下部に **context使用率 / 5時間レート残 / 週間レート残** をプログレスバーで表示する。

```
ctx [████░░░░░░] 42%  5h残 [███████░░░] 73% →2時間15分後  週残 [█████████░] 88% →3日5時間後
```

## 想定環境

- Windows 11 + Windows PowerShell 5.1 (`powershell.exe`)
- Claude Code (Pro契約だとレート枠フィールドが入る)
- 端末は UTF-8 とANSIエスケープに対応していること (WezTerm, Windows Terminal等)

> macOS / Linux / PowerShell 7 でも、エンコーディング設定の調整なしで動く想定 (PS 5.1固有の対策が空振りするだけ)。

---

## 手順

### 1. `statusline.ps1` を配置

`~/.claude/statusline.ps1` を **UTF-8 BOM付き** で保存する。

```powershell
# Claude Code statusline - context / 5h / weekly rate limits
$ErrorActionPreference = 'SilentlyContinue'

# PS 5.1のデフォルト出力はcp932 → █ ░ 等のUnicode文字が ? に化けるためUTF-8固定
[Console]::OutputEncoding = [System.Text.UTF8Encoding]::new($false)
$OutputEncoding           = [System.Text.UTF8Encoding]::new($false)

$ESC = [char]27
$R   = "${ESC}[0m"
$GRN = "${ESC}[32m"
$YEL = "${ESC}[33m"
$RED = "${ESC}[31m"
$DIM = "${ESC}[90m"

$FILL  = [char]0x2588   # █
$EMPTY = [char]0x2591   # ░

function Bar([int]$pct, [int]$width = 10) {
    $pct = [Math]::Max(0, [Math]::Min(100, $pct))
    $f = [int][Math]::Round($pct / 100.0 * $width)
    $e = $width - $f
    return ($FILL.ToString() * $f) + ($EMPTY.ToString() * $e)
}

function UsedColor([int]$used) {
    if ($used -ge 80) { return $RED }
    if ($used -ge 60) { return $YEL }
    return $GRN
}

function RemainColor([int]$remain) {
    if ($remain -le 20) { return $RED }
    if ($remain -le 40) { return $YEL }
    return $GRN
}

$raw = [Console]::In.ReadToEnd()
if (-not $raw) { Write-Host ""; exit 0 }

try { $d = $raw | ConvertFrom-Json } catch { Write-Host ""; exit 0 }

$out = @()

$ctx = $d.context_window.used_percentage
if ($null -ne $ctx) {
    $ctxI = [int][Math]::Round([double]$ctx)
    $c = UsedColor $ctxI
    $out += "ctx ${c}[$(Bar $ctxI)] ${ctxI}%${R}"
}

function ResetRel([object]$epoch) {
    if ($null -eq $epoch) { return "" }
    $dt = [System.DateTimeOffset]::FromUnixTimeSeconds([long]$epoch).LocalDateTime
    $span = $dt - (Get-Date)
    if ($span.TotalSeconds -le 0) { return " ${DIM}→リセット済${R}" }
    $d = [int][Math]::Floor($span.TotalDays)
    $h = $span.Hours
    $m = $span.Minutes
    if ($d -gt 0)    { return " ${DIM}→${d}日${h}時間後${R}" }
    if ($h -gt 0)    { return " ${DIM}→${h}時間${m}分後${R}" }
    return " ${DIM}→${m}分後${R}"
}

$fhUsed = $d.rate_limits.five_hour.used_percentage
if ($null -ne $fhUsed) {
    $fhRem = [int][Math]::Round(100.0 - [double]$fhUsed)
    $c = RemainColor $fhRem
    $reset = ResetRel $d.rate_limits.five_hour.resets_at
    $out += "5h残 ${c}[$(Bar $fhRem)] ${fhRem}%${R}${reset}"
}

$wkUsed = $d.rate_limits.seven_day.used_percentage
if ($null -ne $wkUsed) {
    $wkRem = [int][Math]::Round(100.0 - [double]$wkUsed)
    $c = RemainColor $wkRem
    $reset = ResetRel $d.rate_limits.seven_day.resets_at
    $out += "週残 ${c}[$(Bar $wkRem)] ${wkRem}%${R}${reset}"
}

if ($out.Count -eq 0) {
    Write-Host "${DIM}(no statusline data)${R}"
} else {
    Write-Host ($out -join "  ")
}
```

#### PowerShell 5.1で保存する際の注意 (重要)

UTF-8 BOM付きで保存しないと「5h残」「週残」が文字化けする。

```powershell
# 既にファイルが存在する場合の保存例
$content = Get-Content -Raw .\statusline.ps1
$utf8Bom = New-Object System.Text.UTF8Encoding($true)
[System.IO.File]::WriteAllText("$HOME\.claude\statusline.ps1", $content, $utf8Bom)
```

VS Code等で編集する場合は **エンコーディング: UTF-8 with BOM** を明示すること。

### 2. `~/.claude/settings.json` に statusLine を登録

```json
{
  "statusLine": {
    "type": "command",
    "command": "powershell.exe -ExecutionPolicy Bypass -NoProfile -File C:/Users/<USER>/.claude/statusline.ps1",
    "padding": 2
  }
}
```

- `<USER>` は実環境に合わせる
- `-NoProfile` は profile.ps1 の読み込みをスキップして起動を高速化
- `-ExecutionPolicy Bypass` で署名されていないスクリプトを実行可能に

#### macOS / Linux / PowerShell 7 の場合

```json
{
  "statusLine": {
    "type": "command",
    "command": "pwsh -NoProfile -File ~/.claude/statusline.ps1",
    "padding": 2
  }
}
```

PowerShell 自体が無い環境では bash/zsh で同等処理を書き直す必要がある (本ドキュメントの範囲外)。

### 3. Claude Code を再起動

設定反映には再起動が必要。

---

## 仕様

### 入力 (stdin)

Claude Code が statusLine コマンドに渡す JSON のうち、使用するフィールド:

| フィールド | 型 | 説明 |
|---|---|---|
| `context_window.used_percentage` | int 0-100 | コンテキスト使用率 |
| `rate_limits.five_hour.used_percentage` | int 0-100 | 5時間枠の使用率 |
| `rate_limits.five_hour.resets_at` | int (Unixエポック秒・10桁) | 5時間枠のリセット時刻 |
| `rate_limits.seven_day.used_percentage` | int 0-100 | 週枠の使用率 |
| `rate_limits.seven_day.resets_at` | int (Unixエポック秒・10桁) | 週枠のリセット時刻 |

欠落フィールドは `$null` 扱いでスキップ。`rate_limits` は **Pro契約者のみ** 入る。

### 表示仕様

- **プログレスバー幅:** 10文字 (`█` 塗り / `░` 空)
- **色しきい値:**
  - `ctx` (使用率): `<60%` 緑 / `60-80%` 黄 / `≥80%` 赤
  - `5h残` `週残` (残量): `>40%` 緑 / `20-40%` 黄 / `≤20%` 赤
- **リセット時刻:** 相対表記 (`→4時間40分後`)。絶対時刻 (HH:mm) だと日跨ぎで誤読されるため

---

## トラブルシューティング

| 症状 | 原因 | 対処 |
|---|---|---|
| バーが `?` だらけ | 出力エンコーディングがcp932 | スクリプト冒頭の `[Console]::OutputEncoding` 行が消えていないか確認 |
| 「5h残」「週残」が文字化け | ファイル自体がBOM無しUTF-8 or Shift_JIS | UTF-8 **BOM付き**で保存し直す |
| statusline が空 | stdin が空 / JSONパース失敗 | Claude Code 側のバージョン更新を確認 |
| `5h残` / `週残` が出ない | 無料プランで `rate_limits` フィールドが来ていない | 仕様通り (Pro契約で表示される) |
| 色がつかない | 端末がANSIエスケープ非対応 | Windows Terminal / WezTerm 等を使う |
| スクリプトが実行されない | ExecutionPolicy が Restricted | `-ExecutionPolicy Bypass` を付ける (既に付与済み) |
