# hlbackup - ハードリンクを利用したリモートバックアップツール

hlbackup は、pdumpfs にインスパイアされて作成した、 リモートバックアップツールです。シェルスクリプトで書かれており、rsync を利用したリモートバックアップに対応しています。バックアップ先は「ホスト名/年/月/日」というディレクトリ構造になっており、 毎日のスナップショットをそのディレクトリ下に作成します。 その際、変更のなかったファイルはハードリンクとして生成し、ストレージ容量やコピー時間を削減します。

## 主な特長

* 通常のファイルとしてバックアップするため、バックアップの操作に特別なツールが不要
* 変更の無かったファイルはハードリンクするため、バックアップ時間や容量の節約が可能
* バックアップサーバからの pull によるネットワーク越しでのバックアップが可能
* コピーに rsync を利用しているため、rsync の多彩なオプションが利用可能
* hlbackup-clean という削除ツールを使い、古いバックアップを段階的に削除可能

## 動作に必要なもの

* bash（おそらく sh でも動作しますが未検証）
* rsync
* SSH（おそらく OpenSSH 以外の ssh でも動作します）
* Ruby（削除ツールである hlbackup-clean を使う場合）

## インストール

アーカイブをダウンロードしてください。 ダウンロード後、root で「make install」を行うとインストールできます。

## 関連リンク・記事

* [OSDN.JP 内 hlbackup プロジェクト](https://osdn.jp/projects/hlbackup/)

## 著作権・ライセンス・謝辞

* Copyright © 2009 Taku YASUI, All Rights Reserved.
* Distributed under the GNU GENERAL PUBLIC LICENSE version 2 or later.
* GNU GENERAL PUBLIC LICENSE version 2 （日本語訳）で配布します。

pdumpfs を開発・公開された高林哲さんに感謝します。 pdumpfs がなければ、このソフトは生まれなかったでしょう。 また、rsync, OpenSSH, Ruby を含む、オープンソース・ソフトウエアの作者の方々に感謝します。 これらのソフトウエアがなければ、hlbackup は動作しません。