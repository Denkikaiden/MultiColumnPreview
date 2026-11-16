MultiColumnPreview (MulCoPre) 1.1.1
===================================

An app that lays out text in columns and prints it at exactly the font size you choose.
A preview that matches the printout is always shown on the right side of the window.

(The Japanese manual is "はじめにお読みください.txt".)


■ Installation

1. Double-click "MultiColumnPreview_1.1.1_x64-setup.exe".
   (No administrator rights are needed.)
2. If "Windows protected your PC" appears,
   click "More info", then "Run anyway".
   (This appears because the app is not digitally signed.)
3. Follow the instructions on the screen.

If "MultiColumnPreview" appears in the Start menu, the installation is complete.


■ Usage

1. Paste text into the "Text" box on the left, or open a file.
   (You can also drop a file onto the window.)
2. In the bar at the top, choose the number of columns, the font size and the paper.
   The preview on the right updates immediately.
3. Click "Print" or "Save PDF".

Text is printed at exactly the size you set in pt (it is never shrunk).
The line above the preview shows, for example,
"Text 10.5 pt / 29 characters per line, 24 lines per column",
so you can check that the text is not too small before printing.

You can also change the number boxes (font size, margins, etc.)
with the mouse wheel after clicking in the box.

Vertical writing, setting the size by characters x lines ("Grid"),
header and footer, line numbers and more are in "More settings" on the left.
You can save combinations you use often in "Saved settings".

When you open a Markdown file (.md), it is printed in columns with
headings, bold text, lists, tables, code, images and so on formatted as in a viewer.
Images are loaded relative to the folder of the .md file (images on the web are not loaded).
You can switch this with "Markdown" in "More settings".

Click "Check for updates" in "App settings" at the bottom of the left side
to see whether a newer version is available.
(The display language can also be changed there.)
The app contacts GitHub only when you click it (it does not connect at any other time).
To update, download the new installer from GitHub or BOOTH and run it
(your settings are kept).

The display language follows Windows (Japanese or English).
The text itself is always laid out with Japanese typesetting rules.


■ What's new in 1.1.1

- Long Markdown files (hundreds of pages) now update the preview, save as PDF and print much faster.
- Fixed: when printing a long Markdown file, later pages could differ from the preview.


■ What's new in 1.1.0

- Markdown files (.md) can be printed and saved as PDF in columns, formatted as in a viewer.
- Added "App settings" at the bottom of the left side, with the version and "Check for updates".
  The display language setting was moved here from "More settings".
- Number boxes can be changed with the mouse wheel after clicking in them.
- Long texts (hundreds of pages) now update the preview and save as PDF much faster.
- Images now appear in .md files passed from the Notepad++ plugin (NppPrintPreview).


■ Requirements

Windows 10 / 11 (64-bit)
Microsoft Edge WebView2 Runtime (usually already installed on Windows 10 / 11)


■ Uninstallation

Settings → Apps → Installed apps → MultiColumnPreview → Uninstall

If you check "Delete the application data" during uninstallation,
your last settings (number of columns, font size, etc.) are also deleted.
If you leave it unchecked, they are kept, and the app starts with them
when you install it again.

In both cases, saved settings remain in the following file. Delete it if you no longer need it.
%APPDATA%\MultiColumnPreview\presets.json


■ Terms

This app is freeware. You can use it for free.
You may redistribute the zip file for free, as long as you do not change its contents.
Please do not distribute modified versions or sell it.
The author is not responsible for any damage caused by using this app.

The licenses of the libraries used by this app are in "ライセンス.txt" (in Japanese and English).


■ Download / Contact

denkikaiden
GitHub: https://github.com/Denkikaiden/MultiColumnPreview/releases
BOOTH:  https://denkikaiden.booth.pm/

-------------------------------------------------------------------------------------------------------

MultiColumnPreview（MulCoPre） 1.1.1
====================================

テキストを段組みにして、指定した文字の大きさのまま印刷するアプリです。
画面の右に、印刷結果と同じプレビューがいつも出ています。

（English manual: ReadMe_en.txt）


■ インストール

1. 「MultiColumnPreview_1.1.1_x64-setup.exe」をダブルクリックします。
   （管理者の権限は要りません）
2. 「Windows によって PC が保護されました」と出たら、
   「詳細情報」→「実行」を押します。
   （電子署名をしていないために出る表示です）
3. 画面の案内どおりに進めます。

スタートメニューに「MultiColumnPreview」が出ればインストールできています。


■ 使い方

1. 左の「テキスト」欄に貼り付けるか、ファイルを開きます。
   （ファイルを窓にドロップしても開けます）
2. 上の帯で、段数・文字サイズ・用紙を選びます。
   右のプレビューがすぐ変わります。
3. 「印刷」か「PDF に保存」を押します。

文字の大きさは、指定した pt のまま印刷されます（縮小しません）。
プレビューの上に「本文 10.5pt／1行 ○字・1段 ○行」が出るので、
小さすぎないかを印刷する前に確かめられます。

数値の欄（文字サイズ・余白など）は、欄をクリックしてから
マウスのホイールを回しても増減できます。

縦書き、字数×行数での指定、ヘッダー・フッター、行番号などは
左の「詳細設定」にあります。
よく使う組み合わせは「名前付きの設定」で保存できます。

Markdown のファイル（.md）を開くと、見出し・太字・箇条書き・表・コード・
画像などを整えた見た目のまま、段組みで印刷できます。
画像は .md のある場所を基準に読みます（Web 上の画像は読みません）。
切り替えは「詳細設定」の「Markdown」でできます。

左の欄の一番下「アプリ設定」の「最新版を確認」を押すと、新しい版が出ているかを確かめられます。
（表示言語の切り替えも、この欄にあります）
押したときだけ GitHub に問い合わせます（ほかのときは通信しません）。
新しい版は、BOOTH か GitHub から落としたインストーラーで入れ直せます（設定は残ります）。


■ 1.1.1 で変わったこと

・長い Markdown のファイル（数百ページ）でも、プレビューの組み直しと PDF 保存・印刷が速くなりました。
・長い Markdown のファイルを印刷すると、後ろのページがプレビューと違う結果になることがあったのを直しました。


■ 1.1.0 で変わったこと

・Markdown のファイル（.md）を、整えた見た目のまま段組みで印刷・PDF 保存できるようにしました。
・左の欄の一番下に「アプリ設定」を作り、版の表示と「最新版を確認」を足しました。
　表示言語の切り替えも「詳細設定」からここに移しました。
・数値の欄を、クリックしてからマウスのホイールで増減できるようにしました。
・長い文章（数百ページ）でも、プレビューの組み直しと PDF 保存が速くなりました。
・Notepad++ のプラグイン（NppPrintPreview）から渡した .md でも、画像が出るようにしました。


■ 動く環境

Windows 10 / 11（64 ビット）
Microsoft Edge WebView2 ランタイム（Windows 10 / 11 には通常入っています）


■ アンインストール

設定 → アプリ → インストールされているアプリ → MultiColumnPreview → アンインストール

途中の「アプリケーションデータを削除する」にチェックを入れると、
前回の設定（段数・文字サイズなど）も消えます。
入れなければ残るので、入れ直したときに前回の設定から始まります。

名前付きの設定は、どちらの場合も次のファイルに残ります。要らなければ消してください。
%APPDATA%\MultiColumnPreview\presets.json


■ ご利用について

このアプリはフリーウェアです。無料で使えます。
zip の中身を変えずに無料で配るのであれば、再配布は自由です。
中身を変えたものや、有料での配布はご遠慮ください。
このアプリを使ったことで起きた損害について、作者は責任を負いません。


■ 連絡先

でん⚡きかいでん
BOOTH：https://denkikaiden.booth.pm/
GitHub：https://github.com/Denkikaiden/MultiColumnPreview/releases
