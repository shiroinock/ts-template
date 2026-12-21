# dept: 7

依存ライブラリが最新版からどれだけ遅れているか。最新版までに出たリリースを major / minor / patch に分けて数え、重みを掛けて足したもの([スコアの定義](https://github.com/shiroinock/dept#スコアの定義))。

- 合計 **7** = major 0 × 30 + minor 1 × 3 + patch 4 × 1
- 3 / 4 パッケージが遅れている、0.5 libyears
- ロックファイル:`./pnpm-lock.yaml`

| SCORE | PACKAGE | CURRENT | LATEST | MAJ | MIN | PAT | LIBYEAR | KIND |
| ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| 3 | `typescript` | 7.0.2 | 7.1.2 | 0 | 1 | 0 | 0.4 | dev |
| 3 | `vite` | 8.4.1 | 8.4.4 | 0 | 0 | 3 | 0.0 | dev |
| 1 | `@biomejs/biome` | 2.6.10 | 2.6.11 | 0 | 0 | 1 | 0.0 | dev |

<details>
<summary>最新の依存(1 件)</summary>

| PACKAGE | VERSION | KIND |
| --- | --- | --- |
| `vitest` | 5.1.2 | dev |

</details>

---

[dept](https://github.com/shiroinock/dept) で作成
