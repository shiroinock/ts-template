# dept: 2

依存ライブラリが最新版からどれだけ遅れているか。最新版までに出たリリースを major / minor / patch に分けて数え、重みを掛けて足したもの([スコアの定義](https://github.com/shiroinock/dept#スコアの定義))。

- 合計 **2** = major 0 × 30 + minor 0 × 3 + patch 2 × 1
- 2 / 4 パッケージが遅れている、0.0 libyears
- ロックファイル:`./pnpm-lock.yaml`

| SCORE | PACKAGE | CURRENT | LATEST | MAJ | MIN | PAT | LIBYEAR | KIND |
| ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| 1 | `@biomejs/biome` | 2.6.9 | 2.6.10 | 0 | 0 | 1 | 0.0 | dev |
| 1 | `vite` | 8.4.0 | 8.4.1 | 0 | 0 | 1 | 0.0 | dev |

<details>
<summary>最新の依存(2 件)</summary>

| PACKAGE | VERSION | KIND |
| --- | --- | --- |
| `typescript` | 7.0.2 | dev |
| `vitest` | 5.1.2 | dev |

</details>

---

[dept](https://github.com/shiroinock/dept) で作成
