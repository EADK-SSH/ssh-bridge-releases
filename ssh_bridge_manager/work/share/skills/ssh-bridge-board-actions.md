# Skill: 板控按钮 / 继电器 / 脚本按钮

## 用已有按钮

```bash
curl -s "http://HOST:PORT/actions?board=BOARD&view=agent"
curl -s -X POST -H 'Content-Type: application/json' \
  -d '{"board":"BOARD","id":"reboot"}' http://HOST:PORT/action
```

无 `buttons` 时不要猜 id。SSH-Link 把 `board` 换成 `link`。

## 增改按钮

- 网页：`/board-actions`（保存到配置）
- API：`POST /boards`，`op=set_buttons`；**同 id 再提交 = 覆盖**脚本/参数

```bash
curl -s -X POST -H 'Content-Type: application/json' -d '{
  "op":"set_buttons","name":"BOARD","type":"serial",
  "buttons":[{"id":"enter_uboot","label":"进 U-Boot","enable":true,
    "backend":"script","script":"--lua\nchannel.clear_log()\n..."}]
}' http://HOST:PORT/boards
```

可先用串口/`send_keys` 试通进 U-Boot，再把成功流程写成 `enter_uboot` 按钮。

## 脚本说明（下载）

```bash
curl -s -OJ "http://HOST:PORT/docs/button_script.md"
curl -s -OJ "http://HOST:PORT/share/skills/ssh-bridge-board-actions.md"
```

Lua 优先（首行 `--lua`）；API 见 `button_script.md`。
