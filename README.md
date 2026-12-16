# hanapiqo

Apple Silicon搭載Macで録音、MIDI編集、ミックスができるDAWです。このリポジトリでMac版の正式リリースと更新情報を配信しています。

## hanapiqo 1.0.6 正式版

**[インストール用DMGをダウンロード](https://github.com/fattime73-coder/hanapiqo/releases/download/v1.0.6/hanapiqo-v1.0.6-Apple-Silicon.dmg)**　・　[最新版と更新内容](https://github.com/fattime73-coder/hanapiqo/releases/latest)　・　[これまでのリリース](https://github.com/fattime73-coder/hanapiqo/releases)

Apple Silicon搭載MacとmacOS 13以降が必要です。初めて使うときはDMGを開き、hanapiqo.appを「アプリケーション」にコピーしてください。

### 1.0.6の変更点

ベースは5弦ベースの指弾きとピックの立ち上がりを組み合わせ、ピアノはアップライトピアノの録音で響きを整えました。ドラムの連打や弱い打音、シンセの広がりと強弱も改良しました。長時間録音のWAV保存、MIDIの分割・結合やテンポ変更、Hana Memory、ミキサーも修正しました。

### 以前のバージョンから更新する

**以前の曲も新しい内蔵音源で鳴ります。** 元の響きを残したい場合は、更新前にミックスや各トラックをWAVで書き出してください。プロジェクトの保存形式や録音済みの音声は変わりません。フリーズしたトラックは、解除後に新しい音色で鳴ります。

1. 曲を保存し、録音と再生を止めます。書き出しやフリーズの処理中は完了までお待ちください。
2. **ヘルプ → アップデートを確認…** を選びます。
3. 新しいバージョンが表示されたら、**アップデートをインストール** を選びます。

アプリ内の更新機能がないバージョンは、上のDMGから手動で更新できます。更新の自動確認、自動ダウンロード、自動インストールは初期状態では無効です。

### サンプルソングで音源を試す

1.0.5では内蔵ベース、ドラム、シンセが加わりました。新しい音源を使った曲を試すには、**ファイル → サンプルソング2「Three Petals」…** から編集用コピーの保存先を選び、コピーを開いてSpaceキーを押します。シンセのメロディと伴奏、ベース、ドラムを個別に編集できます。

新しい音源を使って保存した曲は1.0.5以降で開いてください。旧版でも作業する場合は、先に曲と録音素材のコピーを残してください。

### 配布ファイルについて

[更新情報（appcast.xml）](https://github.com/fattime73-coder/hanapiqo/releases/latest/download/appcast.xml)と更新ZIPはSparkleのEd25519署名で保護しています。[1.0.6の検証結果](https://github.com/fattime73-coder/hanapiqo/releases/download/v1.0.6/VERIFICATION.txt)と[SHA-256一覧](https://github.com/fattime73-coder/hanapiqo/releases/download/v1.0.6/SHA256SUMS)も公開しています。

アプリはアドホック署名です。Developer ID署名とApple公証は未実施です。macOSが初回起動を制限した場合は、配布元を確認のうえ[Appleの案内](https://support.apple.com/ja-jp/102445)を参照してください。

[旧版1.0.0のDMG](https://github.com/fattime73-coder/hanapiqo/releases/download/v1.0.0/hanapiqo-v1.0.0-Apple-Silicon.dmg)
