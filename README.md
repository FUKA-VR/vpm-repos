# FUKA VPM Repository

FUKAが公開するShader Core関連パッケージのVPM Listingです。

## インストール

先に各依存パッケージの公式配布元をVCCへ追加してください。

1. [lilxyzw VPM Repository](https://lilxyzw.github.io/vpm-repos/)からShader Coreの配布元を追加します。
2. [Modular Avatar公式サイト](https://modular-avatar.nadena.dev/ja/docs/intro)からModular Avatarを追加します。
3. [FUKA VPM Repository](https://fuka-vr.github.io/vpm-repos/)を追加します。

VCCへ直接登録するListing URLは次のとおりです。

```text
https://fuka-vr.github.io/vpm-repos/index.json
```

## パッケージ

- [FUKA-ShaderCore-SimpleToon](https://github.com/FUKA-VR/ShaderCore-SimpleToon)
- [FUKA-ShaderCore-Modules](https://github.com/FUKA-VR/ShaderCore-Modules)
- [FUKA-ShaderCore-Utility](https://github.com/FUKA-VR/ShaderCore-Utility)

## 管理

`source.json`を編集すると、GitHub Actionsが各GitHub Releaseを収集し、VPM互換の`index.json`と公開ページを生成します。

生成された`index.json`はリポジトリへコミットしません。一度公開したパッケージのReleaseとバージョンは削除しないでください。

公開ページには[VRChat公式のPackage Listing Template](https://github.com/vrchat-community/template-package-listing)を使用しています。`githubRepos`には管理下または信頼済みのリポジトリだけを追加してください。

公式Listingビルダーの既存版スキップ処理では再生成時に過去バージョンが欠落するため、`.github/patches/package-list-action-full-rebuild.patch`で毎回すべてのReleaseを再収集します。ビルダーの固定コミットを更新する場合は、このパッチも再検証してください。
