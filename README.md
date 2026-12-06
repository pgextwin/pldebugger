> [!IMPORTANT]
> **このリポジトリはアーカイブ（読み取り専用）されています。**
>
> `pgextwin` における `pldebugger` の Windows x64 向け最新バイナリ配布およびビルド管理は、中央リポジトリへ移行しました。今後の最新版取得・お問い合わせは以下の移行先をご利用ください。
>
> - **カタログサイト（日本語）**: https://pgextwin.github.io/catalog/ja/
> - **カタログサイト（English）**: https://pgextwin.github.io/catalog/en/
> - **中央リポジトリ**: https://github.com/pgextwin/build
> - **最新バイナリ（中央 Releases）**: https://github.com/pgextwin/build/releases （タグ形式: `pldebugger/v<ver>-windows.<n>`）
> - **Windows CLI 配布元**: https://github.com/pgextwin/catalog/releases
> - **不具合報告・お問い合わせ窓口**: https://github.com/pgextwin/build/issues
>
> ※本リポジトリの過去の Release 資産・タグ・ソース履歴は、履歴参照およびライセンス・署名監査証跡の保全のため読み取り専用で残存しています。新規インストール・更新には上記の中央 Releases またはカタログサイトをご利用ください。

# pldebugger for Windows

Unofficial Windows x64 packaging for EnterpriseDB's PostgreSQL PL/pgSQL debugger.

Windows CI builds upstream [v1.10](https://github.com/EnterpriseDB/pldebugger/releases/tag/v1.10)
at commit `bf57aa61d5eb131ece767cd7a9db0c167787d1e6` for PostgreSQL 15–18.
It uses the upstream MSBuild project and module definition with the installed
PostgreSQL SDK. The package contains `lib/plugin_debugger.dll` and the
`share/extension/pldbgapi` control and SQL files.

## Installation

Copy the package's `lib` and `share` contents into the corresponding directories
of a PostgreSQL installation with the matching major version. Add
`plugin_debugger` to `shared_preload_libraries` in `postgresql.conf` and restart
PostgreSQL. Run `CREATE EXTENSION pldbgapi;` in each database where the debugger
API is needed. The SQL extension version is `1.1`.

## License and source

The pinned [upstream README](https://github.com/EnterpriseDB/pldebugger/blob/bf57aa61d5eb131ece767cd7a9db0c167787d1e6/README-pldebugger.md#licence)
declares Artistic License 2.0 and copyright © 2004–2024 EnterpriseDB Corporation.
The package includes the upstream README and the full [Artistic License 2.0](LICENSE).

Obtain the exact source with:

```sh
git clone https://github.com/EnterpriseDB/pldebugger.git
git -C pldebugger checkout --detach bf57aa61d5eb131ece767cd7a9db0c167787d1e6
```
