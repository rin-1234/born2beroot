*This project has been created as part of the 42 curriculum by rnagai.*

# Born2beRoot

## Description

Born2beRoot は、仮想化を学ぶシステム管理の課題です。
仮想マシン上に GUI のない最小構成のサーバーを構築し、暗号化した LVM パーティション、SSH、ファイアウォール、パスワードポリシー、sudo のルール、監視スクリプトといった厳格な要件を満たすことが目標です。

## Project description

### OS の選択：Debian

安定していて資料が豊富であり、システム管理の初学者に推奨されているため、Debian（最新の安定版）を選びました。Rocky Linux との比較は下記のとおりです。

### 主な設計

- **パーティション:** 暗号化しない `/boot` と、暗号化（LUKS）した領域内の LVM ボリューム（`/`、`/home`、swap）
- **セキュリティポリシー:**
  - AppArmor を起動時に有効化
  - SSH はポート 4242 のみで待ち受け、root ログインは禁止
  - UFW を起動時に有効化し、ポート 4242 のみ許可
  - パスワードは 30 日で失効し、変更は前回から 2 日後以降、失効の 7 日前に警告
  - パスワードは 10 文字以上で、大文字・小文字・数字を含み、同じ文字の連続は 3 文字まで、ユーザー名を含まないこと。変更時は旧パスワードにない文字が 7 文字以上必要（root は対象外）
  - sudo は認証を 3 回までとし、失敗時に独自メッセージを表示。TTY を必須にし、`secure_path` で実行パスを制限し、入出力を `/var/log/sudo/` に記録
- **ユーザー管理:** `root` に加えてユーザー `rnagai` を作成し、`sudo` と `user42` グループに所属。ホスト名は `rnagai42`
- **導入したサービス:** SSH、UFW、AppArmor、sudo、cron。`monitoring.sh` が起動時と 10 分ごとに、システム情報を `wall` で全端末に表示

### Debian vs Rocky Linux

| | Debian | Rocky Linux |
|---|---|---|
| ベース | 独立したコミュニティ版ディストリビューション | Red Hat Enterprise Linux（RHEL）互換 |
| パッケージ | `.deb` / `apt` | `.rpm` / `dnf` |
| 長所 | 導入しやすく、パッケージと資料が豊富 | サポート期間が長く、企業環境に近い |
| 短所 | サポート期間が比較的短く、パッケージが古めのことがある | 設定が複雑で、パッケージが古めのことがある |

### AppArmor vs SELinux

どちらもプログラムができる操作を制限する、強制アクセス制御（MAC）の仕組みです。

| | AppArmor | SELinux |
|---|---|---|
| 方式 | ファイルパスに基づくプロファイル | ファイルやプロセスに付けるラベル |
| 特徴 | 扱いやすいが、制御の細かさは劣る | 細かく制御できるが、設定が難しい |
| 標準採用 | Debian | Rocky Linux |

### UFW vs firewalld

| | UFW | firewalld |
|---|---|---|
| 管理方法 | 単純な許可・拒否ルール | ゾーンとサービス |
| 特徴 | 簡単だが、複雑なネットワークには不向き | 柔軟で、接続を切らずに設定を反映できるが、覚えることが多い |
| 主な利用環境 | Debian、Ubuntu | RHEL、Rocky Linux |

### VirtualBox vs UTM

| | VirtualBox | UTM |
|---|---|---|
| ホスト OS | Windows、Linux、macOS | macOS（と iOS） |
| 技術 | Oracle 製のハイパーバイザー | QEMU ベース |
| 強み | 複数の OS で使え、機能が豊富 | Apple Silicon の Mac で動かしやすい |
| ディスク形式 | `.vdi` | `.qcow2` |

課題の指定に従い、利用できる場合の第一候補である VirtualBox を使いました。

## Instructions

1. VirtualBox で仮想マシンを起動します。
2. ディスク暗号化のパスフレーズを入力し、ログインします。
3. ホストから SSH で接続します（NAT の場合は、ホストのポート 4242 をゲストの 4242 に転送する設定が必要です）。

   ```sh
   ssh rnagai@127.0.0.1 -p 4242
   ```

4. 署名を確認する場合は、**仮想マシンを起動する前に**次を実行し、`signature.txt` と比較します。

   ```sh
   sha1sum <マシン名>.vdi
   ```

## Resources

- [Debian 管理者ハンドブック](https://www.debian.org/doc/manuals/debian-handbook/)
- [Debian Wiki: AppArmor](https://wiki.debian.org/AppArmor)
- [Debian Wiki: LVM](https://wiki.debian.org/LVM)
- [Rocky Linux ドキュメント](https://docs.rockylinux.org/)
- [sudoers マニュアル](https://www.sudo.ws/docs/man/sudoers.man/)
- [VirtualBox ドキュメント](https://www.virtualbox.org/wiki/Documentation)
- [UTM ドキュメント](https://docs.getutm.app/)

### AI の利用

`README.md` の下書き、構成、日本語化に AI（Claude Code）を使いました。比較表と参考資料の一覧も含みます。
