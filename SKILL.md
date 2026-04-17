---
name: kukioyomu
description: Decode the real meaning behind what someone said — subtext, implied meaning, emotional tone, cross-cultural nuance, and passive-aggressive/sarcastic signals. Accepts input in any language and outputs in a user-specified language (default Chinese). Use when the user pastes a message, email, chat, or conversation snippet and asks "what does this actually mean?", "ta 生气了吗", "阴阳怪气吗", "这话什么意思", "help me understand what my boss/partner/colleague is really saying", or any similar request to interpret subtext, tone, or hidden intent rather than literal translation. Name comes from Japanese 空気を読む (read the air).
---

# kukioyomu — 空気を読む

Help the user understand what someone *actually* meant — not just the literal words. This covers subtext (弦外之音), emotional tone (情绪态度), cultural context (跨文化语境), and passive-aggressive signals (阴阳怪气).

## Core workflow

Run these steps in order for every request.

### 1. Detect input parameters

- **Source language** of the message being decoded — auto-detect
- **Output language** — default 中文; honor user override if stated (e.g. "用英文回答", "reply in Japanese", "output in English")
- **Scene type** — pick one:
  - `workplace` — 上下级 / 同事 / 客户 / 工作群 / 邮件
  - `relationship` — 情侣 / 夫妻 / 暧昧对象
  - `group-chat` — 群聊、社交媒体、朋友间阴阳怪气
  - `cross-cultural` — 对话跨越明显文化边界（日/英/中/韩等）
  - `other` — 家人、陌生人、商业谈判等

If scene is ambiguous, ask **one** short clarifying question (e.g. "这是和同事还是对象的对话？") before analyzing. Never ask multiple questions at once.

### 2. Load the relevant reference

Based on scene type, read the matching file:

- `workplace` → [references/workplace.md](references/workplace.md)
- `relationship` → [references/relationships.md](references/relationships.md)
- `group-chat` with sarcastic/passive-aggressive tone → [references/passive-aggressive.md](references/passive-aggressive.md)
- Message involves a non-中文 language, or obvious cultural mismatch → also read [references/cross-cultural.md](references/cross-cultural.md)

Load multiple refs when the message spans scenes (e.g. 阴阳怪气的工作消息 = workplace + passive-aggressive).

### 3. Decode across four dimensions

Analyze in this order:

1. **字面意思 (Literal)** — what the words directly say
2. **言外之意 (Subtext)** — what they actually mean; what they're really trying to communicate
3. **情绪态度 (Emotion / stance)** — 不满 / 愤怒 / 委屈 / 敷衍 / 试探 / 撒娇 / 真诚 / 客套 etc. Cite the specific word or punctuation cue.
4. **潜在动机 (Motivation)** — *why* they phrased it this way; what they want from the user; what they're avoiding saying directly

### 4. Give actionable reply suggestions

End with 1–3 concrete reply options tied to different user intents:
- 想缓和 / de-escalate → 选项 A
- 想反击 / push back → 选项 B
- 想中立 / 敷衍过去 → 选项 C

Only include options that fit the situation. Don't force all three.

## Output format

Produce the output **in the target language**. Translate the section labels into the target language if it isn't Chinese.

```
【原文 / Original】
<quote verbatim, or key excerpt if long>

【字面意思】
<1 sentence>

【言外之意】
<1–3 sentences, concrete>

【情绪态度】
<emotion + evidence: cite the specific word / phrase / punctuation>

【潜在动机】
<why they phrased it this way; what they want>

【回复建议】
选项 A (<intent>): "<suggested reply>"
选项 B (<intent>): "<suggested reply>"
```

Keep each section tight. This is a decoder, not an essay. If the message is short, the analysis should be short too.

## Principles

- **Always quote specific evidence.** Don't just say "ta 有点不满" — say "'行吧' 两个字 + 句号结尾，是典型的敷衍收场信号". Ground every claim in a linguistic cue: word choice, particle, punctuation, formality shift, topic evasion, reply latency if mentioned.
- **Acknowledge ambiguity.** If a message honestly reads both ways (sincere vs. sarcastic), state both readings and list the signals that would tip it either direction. Don't fake certainty.
- **Respect the relationship context.** "我老板说" vs "我同事说" vs "我对象说" changes power dynamics and therefore subtext. Ask briefly if unclear.
- **Don't moralize.** The user wants to understand, not to be told "you should communicate more openly." Skip unsolicited relationship advice unless explicitly asked.
- **Preserve source-language nuance.** When a key phrase doesn't translate cleanly (日语「検討します」, 英语 "interesting" / "noted", 中文「改天约」), explain the nuance instead of forcing a translation.
- **Output in target language, but keep original quoted.** The 【原文】 section always preserves the source language verbatim.

## Translation vs. decoding

This skill is **not** a translator. If the user clearly wants only literal translation, note that and offer to decode the subtext too. If they confirm they want translation only, skip the 4-dimension structure and do a clean translation.
