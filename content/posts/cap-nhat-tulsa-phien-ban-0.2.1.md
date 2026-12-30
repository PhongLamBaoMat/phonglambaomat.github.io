+++
date = '2026-12-28T16:47:55+07:00'
description = 'Phiên bản này mở rộng đáng kể phạm vi thu thập dữ liệu (crawler), bổ sung 35 trình thu thập (spider) mới và 69 nguồn cấp dữ liệu RSS mới, đồng thời loại bỏ 37 nguồn tin đã lỗi thời và khắc phục các vấn đề hiện có của hệ thống thu thập dữ liệu.'
title = 'Cập nhật Tulsa phiên bản 0.2.1'
categories = ['Tulsa']
author = 'PhongLamBaoMat'
+++

https://github.com/PhongLamBaoMat/tulsa/releases/tag/0.2.1

## Tóm tắt
- Nguồn mới: bổ sung 35 trình thu thập và 69 nguồn cấp dữ liệu RSS để mở rộng phạm vi bao phủ nội dung về an ninh mạng.
- Dọn dẹp nguồn: loại bỏ 5 trình thu thập và 32 nguồn cấp dữ liệu RSS đã lỗi thời.
- Sửa lỗi: cập nhật 18 nguồn hiện có, đồng thời khắc phục các vấn đề liên quan đến xác thực XPath và tích hợp Sentry SDK.
- Nâng cấp các thành phần phụ thuộc (dependency): nâng cấp thư viện `crawlee` từ phiên bản 1.0.4 lên 1.11.9.
- Cải tiến phát triển: Cci thiện các trình kích hoạt CI (CI triggers) cho các kiểm tra Python và loại bỏ các cấu hình loại trừ (suppressions) không còn cần thiết trong BasedPyright.

## Đã thêm các trình thu thập dữ liệu (spider)

- Thêm whitehub.net
- Thêm jamf.com
- Thêm zerosploit.co
- Thêm blog.probe.ac
- Thêm aisi.gov.uk
- Thêm team-cymru.com
- Thêm remedio.io
- Thêm slcyber.io
- Thêm sentinelone.com
- Thêm fogsecurity.com
- Thêm jeroengui.be
- Thêm hackandhide.com
- Thêm infoblox.com
- Thêm reveng.ai
- Thêm blog.hrncirik.net
- Thêm diligence.security
- Thêm gmo-cybersecurity.com
- Thêm foxio.io
- Thêm striga.ai
- Thêm eshard.com
- Thêm exploitpack.com
- Thêm h4c.team
- Thêm skill-manager.fr
- Thêm hhj4ck.github.io
- Thêm withsecure.com
- Thêm tacitosecurity.com
- Thêm lucidbitlabs.com
- Thêm rootkit.zone
- Thêm openzeppelin.com
- Thêm df-f.com
- Thêm bacs.admin.ch
- Thêm etugen.io
- Thêm dreamgroup.com
- Thêm lumen.com
- Thêm desecurity.io

## Đã thêm các nguồn RSS

- Thêm 0day-rubbish.com
- Thêm pwn2nice.pages.dev
- Thêm 0x90.sh
- Thêm mathewsolnik.com
- Thêm rogueauthority.org
- Thêm exploitbench.ai
- Thêm typhooncon.com
- Thêm k4r4nx.github.io
- Thêm blog.himanshuanand.com
- Thêm dbg.re
- Thêm poljak-engineering.com
- Thêm gabdevele.dev
- Thêm mtowalski.github.io
- Thêm devsh0.github.io
- Thêm delphoslabs.com
- Thêm agus.red
- Thêm events.ccc.de
- Thêm tij.me
- Thêm shinigami.so
- Thêm jankopecky.net
- Thêm bughuntingjourney.com
- Thêm knoxcall.com
- Thêm code610.blogspot.com
- Thêm zeroscience.mk
- Thêm zeltser.com
- Thêm nitrohex.com
- Thêm blog.otterpwn.com
- Thêm piyolog.hatenadiary.jp
- Thêm labs.beazley.security
- Thêm malbearlabs.com
- Thêm badbyte.io
- Thêm norforge.com
- Thêm s3v3ru5.github.io
- Thêm derp.ca
- Thêm vielite.github.io
- Thêm paul.koeck.dev
- Thêm rgjny.me
- Thêm reversinglabs.com
- Thêm d3voo.com
- Thêm safedep.io
- Thêm hardwarehax.com
- Thêm engineers.ntt.com
- Thêm secvalley.sa
- Thêm levelblue.com
- Thêm blog.offseclabs.tech
- Thêm techcommunity.microsoft.com MicrosoftThreatProtectionBlog
- Thêm techcommunity.microsoft.com MicrosoftSecurityBlog
- Thêm techcommunity.microsoft.com MicrosoftEntraBlog
- Thêm aftermathlabs.net
- Thêm p3rr0x.github.io
- Thêm gkarchemsky.com
- Thêm hackerforce.io
- Thêm adamnet.works
- Thêm immunefi.com
- Thêm medium.com/@armaanpathan
- Thêm johnjean.io
- Thêm cyku.tw
- Thêm phonglambaomat.github.io
- Thêm morph3.blog
- Thêm malspark.com
- Thêm mushroom.cat
- Thêm blog.arkark.dev
- Thêm xenops.ae
- Thêm brosu.dev
- Thêm nasm.re
- Thêm 0x3lk.github.io
- Thêm qyn.app
- Thêm gikaku.net
- Thêm varik.dev

## Đã xóa spider

- Xóa các nhật ký thông tin (info logs) không cần thiết
- Xóa labs.withsecure.com
- Xóa blogs.blackberry.com
- Xóa 21verses.blog
- Xóa redops.at

## Đã xóa RSS

- Xóa hysler.net
- Xóa cryptographycaffe.sandboxaq.com
- Xóa 5ec.top
- Xóa trustwave.com
- Xóa silobreaker.com
- Xóa phishlabs.com
- Xóa legitsecurity.com
- Xóa infracloud.io
- Xóa df-f.com
- Xóa cybereason.com
- Xóa cyberark.com
- Xóa atredis.com
- Xóa whoamianony.top
- Xóa vectorize.re
- Xóa techcommunity.microsoft.com MicrosoftSecurityExperts
- Xóa techcommunity.microsoft.com Vulnerability-Management
- Xóa shorsec.io
- Xóa research.meekolab.com
- Xóa programlife.net
- Xóa malcrove.com
- Xóa labs.cognisys.group
- Xóa danielchronlund.com
- Xóa cyberwarfare.live
- Xóa blogs.juniper.net
- Xóa blog.sekoia.io
- Xóa blog.kandji.io
- Xóa blog.lumen.com
- Xóa blog.convisoappsec.com
- Xóa blog.back.engineering
- Xóa blog.decurity.io
- Xóa blog.openzeppelin.com
- Xóa parsiya.net

## Sửa lỗi

- Cập nhật varonis.com
- Cập nhật vaadata.com
- Cập nhật syonsecurity.com
- Cập nhật threatlabs.netskope.com/rss.xml
- Cập nhật acceis.fr
- Cập nhật newtonpaul.com
- Cập nhật research.intezer.com
- Cập nhật engineers.ntt.com
- Cập nhật malicious.group
- Cập nhật semperis.com
- Cập nhật medium.com
- Cập nhật lorenzomeacci.com
- Cập nhật irisc2.com
- Cập nhật hacken.io
- Cập nhật dvuln.com
- Cập nhật cyfrin.io
- Cập nhật aisle.com
- Cập nhật nccgroup.com
- Phát hiện truy vấn XPath không hợp lệ đối với dazesecurity.io
- Sửa lỗi các tích hợp với sentry-sdk 3

## Các phụ thuộc (Dependencies)

- Nâng cấp `crawlee` từ phiên bản 1.0.4 lên 1.11.9

## Các tác vụ khác

- Kích hoạt các kiểm tra Python khi tệp `uv.lock` thay đổi
- Loại bỏ các cấu hình loại trừ (suppressions) lỗi thời trong basedpyright
