# Google Antigravity 登录排查：扫码、短信验证和应用一直等待

反重力（Antigravity）扫码后，手机可能进入两种不同的页面。**短信编辑页里已经有收件人和正文，表示这次需要由手机发出短信；页面出现验证码输入框，表示需要接收验证码。**

[跳跳 AI 反重力登录指南](https://tiaotiaoai.cc/zh/guides/antigravity) · [Google AI Pro 和 Ultra 的开通条件](gemini.md)

## 电脑显示 Google 登录二维码，手机怎么扫？

用手机浏览器打开 Google，点头像核对邮箱是否与电脑上要登录的账号相同。手机自带相机对准电脑上的完整二维码，点取景框中的链接。确认是本人刚发起的登录请求，按手机提示操作，结果会显示在原电脑窗口。

## 相机扫不出码，或只有一台设备怎么办？

调亮电脑屏幕、擦净镜头，手机从距离屏幕约 30 厘米的位置调整焦距，让二维码四角全部入镜。Android 内置相机扫码通常需要 Android 9 或更高版本。

- **有另一台已登录设备**：在 Google 登录身份确认页保留二维码，用另一台已登录同一账号的设备打开 [g.co/verifyaccount](https://g.co/verifyaccount)。此入口适用于部分登录确认场景。
- **只有一台设备**：查看二维码下方是否提供「试试其他方式」（Try another way），可用选项由 Google 当前页面决定。

[Google 扫码登录说明](https://support.google.com/accounts/answer/9283368?hl=zh-Hans)

## 扫码后打开短信编辑页，为什么没收到验证码？

这一步由手机发送短信。确认编辑页来自本人刚发起的 Google 验证，收件人和短信内容保持页面原样。双卡手机可选择能正常发短信的 SIM 卡。发送后回到原验证页查看结果。

手机提示发送失败时，可检查信号和余额，向运营商确认是否可以给该号码发送短信，以及如何计费。手机显示「已发送」仅代表短信已发出，是否通过验证以 Google 页面的结果为准。

## 页面要求输入验证码，短信一直没来怎么办？

核对页面显示的手机号尾号、手机信号和垃圾短信箱。等几分钟仍未收到，页面若提供「接听电话」，可以改用语音验证。

提示「此电话号码用于验证的次数过多」时，按 [Google 手机验证说明](https://support.google.com/accounts/answer/114129?hl=zh-Hans)处理。已无法使用原手机的情况可参考[两步验证常见问题](https://support.google.com/accounts/answer/185834?hl=zh-Hans)和[账号恢复指南](https://support.google.com/accounts/answer/7682439?hl=zh-Hans)。

## 浏览器已经登录成功，Antigravity 为什么还在等待？

- **浏览器显示成功，应用停在登录页**：切回 Antigravity，点「Back」返回，从应用重新发起一次登录。
- **点击登录没有打开浏览器**：选「Copy sign-in link」，将该链接粘贴到本人浏览器的地址栏完成登录。登录链接仅供本人使用。
- **仍然无法进入应用**：点登录页的「Having trouble signing in?」，或查看 [Antigravity 应用故障排查](https://antigravity.google/docs/troubleshooting/)。

## Verification Required 和 Account Not Eligible 各指什么？

**Verification Required（需要验证）**：Google 要求确认身份。手机已确认、电脑反复回到验证页时，核对两端所选邮箱。仍然循环可通过「Having trouble signing in?」反馈。

**Account Not Eligible（账号不符合条件）**：个人账号需满足地区要求，使用者须年满 18 岁。出现年龄未验证提示时，可按官方页面完成确认。公司或学校账号的权限由所在组织管理。[Antigravity 账号和地区要求](https://antigravity.google/docs/faq/)

## Gemini 能用，反重力进不去，需要重新充值吗？

用充值时的邮箱打开 [Google One](https://one.google.com/) 查看套餐和到期日。Google AI Pro 或 Ultra 仍有效时，无需为登录故障重复充值。扫码失败、应用等待和额度用完都无法单独证明订阅失效。

同一账号在到期前变成免费版时，可通过[店铺售后](order-help.md)提供订单号及订阅状态截图。截图隐去个人资料、二维码、验证码和登录链接。

## Gemini 代充前，怎么免费试用反重力？

符合条件的个人 Google 账号可以用免费版登录 Antigravity。在浏览器中选择准备充值的邮箱，完成验证后回到应用，发一条简单消息。能收到回复说明登录和基本对话正常；是否开通付费会员可在 Google One 查询。

[返回 AI 充值指南](README.md)

---

扫码验证部分改编自花渡（Huadu）的[扫码验证教程](https://github.com/air-rem/antigravity-guide/blob/main/docs/qr-verify-guide.md)，结合 Google 官方资料整理。以下许可适用于所引用的教程内容。

<details>
<summary>MIT License</summary>

Copyright (c) 2026 花渡 (Huadu) · https://guide.rtxk.us

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

</details>
