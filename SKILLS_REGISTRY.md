# SKILLS REGISTRY

Danh mục chính: [MASTER_MATRIX.csv](MASTER_MATRIX.csv). Mỗi URL là một ứng viên nghiên cứu, không phải xác nhận đã cài hoặc được phép thương mại. Mã nguồn và model có thể áp dụng giấy phép khác nhau.

| Loại | Ý nghĩa |
|---|---|
| skill | Hướng dẫn/quy trình cho tác nhân |
| engine | Công cụ chạy/render/xử lý |
| tool | Công cụ sản xuất hoặc template |
| tts | Tổng hợp giọng nói |
| asr | Nhận dạng giọng nói |
| model-tool | Công cụ sử dụng model, cần kiểm weights riêng |
| skill-manager | Quản lý và cài skill, không chạy mặc định |

Trạng thái CP00: 19 METADATA_VERIFIED; chưa audit đầy đủ và chưa kiểm thử trên repo này. Các trường license, commit, phần cứng và quyền thương mại phải xác minh từng nguồn. Không dùng số sao làm bằng chứng chất lượng.

## CP01 — Archived research sources

| Upstream | License | Selected files | Local path |
|---|---|---:|---|
| [dunkeyyfong/ai-film-director](https://github.com/dunkeyyfong/ai-film-director/tree/eeb6da7bf61efe0c12711f152ac74a068c1817f6) | MIT | 9 | [Snapshot](01-director/vendor/ai-film-director) |
| [salomonMuriel/media-production-skills](https://github.com/salomonMuriel/media-production-skills/tree/6ba42845c9d355776fb10091e47ee32e035509fc) | MIT | 14 | [Snapshot](02-screenwriter/vendor/media-production-skills) |
| [madhavsomani/animation-skills](https://github.com/madhavsomani/animation-skills/tree/d2b562dd4a0aa1a8cf7d6a35b6719318cf372c51) | MIT | 12 | [Snapshot](04-animation-2d/vendor/animation-skills) |
| [square-zero-labs/video-prompting-skill](https://github.com/square-zero-labs/video-prompting-skill/tree/79ecf65e696733670850cc3fe15e0c844e47bdeb) | Apache-2.0 | 6 | [Snapshot](06-video-generation/vendor/video-prompting-skill) |

No runtime certification. Original LICENSE and applicable notices are retained. See UPSTREAM.md in each snapshot. Model, asset, vendor and dependency licensing remain separate.

## CP02 — Archived research sources

| Upstream | Code license | Added files | Local path |
|---|---|---:|---|
| [pnnbao97/VieNeu-TTS](https://github.com/pnnbao97/VieNeu-TTS/tree/e5013a1cadc2c754e292edc89bc7da0abfb42c96) | Apache-2.0 | 10 | [Snapshot](08-voice-vietnamese/vendor/VieNeu-TTS) |
| [hexgrad/kokoro](https://github.com/hexgrad/kokoro/tree/dfb907a02bba8152ca444717ca5d78747ccb4bec) | Apache-2.0 | 7 | [Snapshot](09-voice-english/vendor/kokoro) |
| [myshell-ai/MeloTTS](https://github.com/myshell-ai/MeloTTS/tree/209145371cff8fc3bd60d7be902ea69cbdb7965a) | MIT | 7 | [Snapshot](10-voice-multilingual/vendor/MeloTTS) |
| [ACE-Music/ACE-Step](https://github.com/ACE-Music/ACE-Step/tree/1bee4c9f5b43e30995f8d4d33b3919197ce1bd68) | Apache-2.0 | 6 | [Snapshot](11-music/vendor/ACE-Step) |
| [salomonMuriel/media-production-skills](https://github.com/salomonMuriel/media-production-skills/tree/6ba42845c9d355776fb10091e47ee32e035509fc) | MIT | 9 | [Snapshot](02-screenwriter/vendor/media-production-skills/skills/sound-design) |
| [DanielSWolf/rhubarb-lip-sync](https://github.com/DanielSWolf/rhubarb-lip-sync/tree/9b9573cd21b253c9ba58739bbd1aa0b50b991bff) | MIT + bundled notices | 8 | [Snapshot](13-lip-sync/vendor/rhubarb-lip-sync) |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp/tree/1cffd26ecde93c58913779ba22f66c90afc60ebd) | MIT | 7 | [Snapshot](14-subtitles/vendor/whisper.cpp) |

Selected sources only; no executable workflow or runtime certification. Separate model, voice, asset, vendor and dependency terms must be reviewed. Original LICENSE/NOTICE/CREDITS and provenance are retained.
