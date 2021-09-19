# 開発環境構築手順書
開発環境を構築するときに毎回調べ直さなくて済むように手順をまとめておきます。  

## wsl2/debian
### 初回起動
1. 以下のコマンドを実行する。
```
sudo apt update
sudo apt upgrade
sudo apt install ssh
sudo apt install xorg-dev
sudo apt install mesa-utils
```
2. Debianの[設定ファイル](../tree/main/wsl/debian)を追加する。
3. glxgearsコマンドを実行し、ウィンドウが描画できるか確認する。  
VcXsrvを起動するときは-acオプションを忘れないこと  
VcXsrvのファイアウォール設定でパブリックネットワークがブロックされていないか確認  
ブロックされている場合スコープからローカルサブネットを許可

### SSH接続
wslではinitプロセスが特殊なためsshdが自動で起動しない。  
ssh接続ができない場合サーバー側で以下のコマンドを手動で実行する。  
`sudo /etc/init.d/ssh start`  
sshサーバーが起動できたら以下のコマンドでssh接続する。  
`ssh <username>@localhost`  
