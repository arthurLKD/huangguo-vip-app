# 签名密钥与本地构建说明
#
# CI（GitHub Actions）在构建 release 前会从 Secrets 还原：
#   KEYSTORE_BASE64 -> android/app/keystore.jks
#   KEYSTORE_PASSWORD / KEY_ALIAS / KEY_PASSWORD -> android/key.properties
#
# 本文件仅说明备份位置，绝不提交真实凭据到仓库。

签名密钥备份（请自行妥善保管，丢失后无法覆盖升级已安装的应用）：
- 密钥库: /var/minis/workspace/huangguo-signing/keystore.jks
- 口令文件: /var/minis/workspace/huangguo-signing/password.txt
- 别名: huangguo
- 证书主体: CN=Huangguo VIP Fork, O=arthurLKD, C=CN
- 有效期: 30 年（10950 天）

SHA-256 指纹见同目录 keystore.sha256.txt。

## 本地构建 release
```bash
cp /path/to/keystore.jks android/app/keystore.jks
cat > android/key.properties <<'EOF'
storeFile=keystore.jks
storePassword=<口令>
keyAlias=huangguo
keyPassword=<口令>
EOF
flutter build apk --release --split-per-abi
```
未提供 key.properties 时，build.gradle.kts 会自动回落 debug 签名（仅供测试）。

注意：android/key.properties 与 *.jks 已加入 .gitignore，不要提交。