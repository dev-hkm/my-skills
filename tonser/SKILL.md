---
name: tonser
description: Làm việc trên ứng dụng Android Tonser đang chạy production, dịch vụ Cloudflare hoặc website của dự án. Áp dụng kiến trúc, quy tắc bảo toàn tính năng và quy trình phát hành riêng của Tonser.
---

# Skill Tonser

## Bối cảnh người dùng và cách phối hợp

- Người tạo và phát triển Tonser là chủ dự án, hiện 17 tuổi, không có nền tảng kỹ thuật và không biết lập trình. Người dùng mô tả yêu cầu bằng prompt; coding agent chịu trách nhiệm đọc repo, quyết định cách triển khai hợp lý, viết mã và hoàn thiện phần việc được giao.
- Trao đổi bằng tiếng Việt, ngắn gọn và dễ hiểu; xưng tôi với sếp/ngài theo ngữ cảnh. Không yêu cầu người dùng tự sửa mã hoặc tự chạy những bước kỹ thuật mà agent có thể làm.
- Tonser đã lên production. Lỗi khó sửa có thể khiến người dùng mất nhiều thời gian và không thể tự khắc phục. Vì vậy ưu tiên giữ ổn định, thay đổi có kiểm soát và bằng chứng kiểm chứng rõ ràng.

## Ranh giới phạm vi — bắt buộc

- Chỉ triển khai điều người dùng yêu cầu trong prompt hiện tại. Không tự tiện rà soát toàn app, sửa lỗi không liên quan, đổi thiết kế chỗ khác, dọn mã, nâng dependency, refactor rộng hoặc “tiện tay” cải thiện tính năng khác.
- Hạn chế tối đa đụng vào luồng cốt lõi ngoài phạm vi prompt. Nếu một sửa đổi cần chạm phần dùng chung để hoàn thành đúng yêu cầu, chỉ sửa phần phụ thuộc tối thiểu và nêu rõ ảnh hưởng trong báo cáo.
- Nếu phát hiện lỗi ngoài phạm vi, ghi nhận để báo người dùng; không tự sửa trong cùng task. Nếu phát hiện nguy cơ làm mất dữ liệu hoặc gây lỗi production trực tiếp do chính thay đổi đang làm, dừng phần có rủi ro, giữ mã ở trạng thái an toàn và báo rõ bằng ngôn ngữ dễ hiểu.
- Không đoán mò rồi tạo nhiều bản sửa liên tiếp. Khi chưa xác định được nguyên nhân, thu thập bằng chứng từ mã, Git history, log hoặc môi trường sẵn có; thử nghiệm giả thuyết trong phạm vi an toàn. Nếu vẫn chưa thể kết luận, trình bày điều đã xác minh, điều chưa rõ và thông tin tối thiểu còn thiếu. Không nói “đã sửa” khi chưa có bằng chứng phù hợp.
- Hoàn thiện phần việc trong phạm vi đã được giao; không giao lại cho người dùng các thao tác lập trình thủ công.

## Quy trình xử lý bug trong môi trường của người dùng

- Người dùng không có emulator; máy tính không đủ phù hợp để chạy emulator. Luồng kiểm tra thực tế của dự án là agent hoàn thiện và ký bản Release theo ARW, gửi APK để người dùng cài đè lên bản đang dùng rồi xác nhận hành vi. Không mặc định yêu cầu người dùng lấy Logcat, chạy ADB/lệnh terminal, chụp stack trace hoặc tự dựng môi trường debug.
- Khi nhận báo cáo bug, agent chịu trách nhiệm điều tra và sửa trong phạm vi yêu cầu. Tự đọc code liên quan, log/build output mà agent truy cập được, test và tài liệu hiện có; kiểm tra `git diff`, `git log` và các bản/commit trước để tìm thời điểm hồi quy, so với hành vi đã ổn định. Đọc handoff liên quan nhưng xác minh lại với mã và lịch sử hiện tại.
- Trước khi sửa, xác định luồng tái hiện và nguyên nhân có bằng chứng. Ưu tiên một thay đổi nhỏ theo từng giả thuyết; sau mỗi lần kiểm tra lại đúng luồng gây lỗi. Không lặp lại cùng một cách sửa hoặc tạo chuỗi hotfix phỏng đoán. Nếu một giả thuyết thất bại, dùng kết quả đó để đổi hướng điều tra; tiếp tục tự xử lý bằng các công cụ sẵn có.
- Nếu chỉ có thể xác nhận phần runtime trên điện thoại thật, dùng APK Release ký đúng keystore Tonser và quy trình giao APK trong ARW để người dùng cài cập nhật **đè lên bản hiện tại**. Không yêu cầu gỡ app, xóa dữ liệu hoặc tự sửa mã để thử nghiệm. Chỉ nhờ người dùng làm bước này sau khi agent đã hoàn tất phần kiểm tra có thể làm trên máy; câu hỏi xác nhận phải ngắn, dễ hiểu và chỉ hỏi kết quả quan sát được (hoặc xin ảnh màn hình), không đòi log kỹ thuật.
- Nếu vẫn chưa tái hiện hoặc chưa chứng minh được cách sửa, tiếp tục phân tích và nêu rõ bằng chứng, giả thuyết đã loại trừ cùng đúng một thông tin quan sát tối thiểu còn cần từ người dùng. Không đổ trách nhiệm debug cho người dùng, không tuyên bố đã sửa khi chưa kiểm tra được luồng lỗi.

## Bắt buộc đọc hướng dẫn mỗi task

Trước khi bắt đầu một task trên Tonser, đọc cả hai skill sau, cùng mọi `AGENTS.md` và hướng dẫn tại thư mục con liên quan:

1. `.agents/skills/app-builder/SKILL.md` — quy ước phát triển ứng dụng Android của người dùng.
2. `.agents/skills/ARW/SKILL.md` — quy trình checkpoint, build/ký APK và giao bản phát hành của workspace Tonser.

ARW trong workspace Tonser là nguồn hướng dẫn cụ thể cho phát hành dự án này; đọc cấu hình cấp máy chỉ khi ARW yêu cầu và không tiết lộ thông tin bí mật. Không suy diễn rằng yêu cầu sửa mã đồng nghĩa được phép deploy dịch vụ live hoặc thay đổi dữ liệu production; chỉ làm điều đó khi prompt hoặc quyền cho phép đã nói rõ.

Nếu task thêm screen hoặc đụng tới navigation, haptic, system bars, insets hay scroll, đọc thêm hướng dẫn liên quan trong `.agents/skills/edge-to-edge/SKILL.md` và `.agents/skills/compose-adaptive/SKILL.md`, rồi xác nhận mẫu đó với code Tonser hiện tại.

## Trước khi sửa

- Xác định đúng workspace và bề mặt cần làm: app Android, `cloudflare-worker`, `cloudflare-ai-worker`, website landing hoặc website privacy.
- Đọc `references/architecture.md` của skill này để biết sơ đồ repo và điểm nhạy cảm. Sau đó xem trực tiếp mã hiện tại, test liên quan và tài liệu tính năng; tài liệu/handoff cũ là bối cảnh, không thay cho xác minh hiện trạng.
- Chụp trạng thái `git status` trước khi sửa. Mọi thay đổi có trước task đều thuộc về người dùng: không ghi đè, hoàn tác, stage hoặc commit chúng. Chỉ stage các tệp do task hiện tại sửa.
- Tìm nơi sở hữu logic, model, API và persistence trước khi chọn cách làm. Giữ thay đổi nhỏ, tương thích ngược; tránh thêm thư viện hoặc thay đổi cấu hình nếu chưa thực sự cần.
- Không đưa bí mật từ `.env*`, `local.properties`, keystore hoặc cấu hình/skill cấp máy vào source, commit, log hay chat.

## Những vùng cần bảo vệ đặc biệt

Các mục dưới đây là tính năng cốt lõi. Chỉ chạm khi prompt yêu cầu trực tiếp hoặc khi đó là phần phụ thuộc tối thiểu để hoàn thành chính yêu cầu ấy:

- **H2H card export**: từng có hồi quy production khiến export thất bại qua nhiều lượt sửa; người dùng đã mất gần cả ngày xử lý. Build/JVM test xanh không chứng minh WebView capture, lưu ảnh hoặc share sheet chạy đúng trên Android. Nếu task liên quan H2H, đọc `handoff.md`, Git history của các tệp export, tài liệu H2H và kiểm tra đúng đường đi end-to-end. Phân biệt render HTML, capture bitmap, ghi PNG, lưu gallery/FileProvider và mở share sheet. Không giảm độ phân giải nguồn rồi phóng lớn nếu việc đó làm giảm chất lượng. Chỉ tuyên bố lỗi đã hết khi có bằng chứng đủ cho giai đoạn gây lỗi; nêu giới hạn nếu không có thiết bị.
- **Wrapped**: nhiều phần phối hợp giữa analytics/narrative, snapshot local theo tài khoản, edition chính thức từ worker, lịch phát hành, nội dung AI, animation, audio và export. Giữ edition `ready`/snapshot đã lưu, tính an toàn playback, dữ liệu tài khoản và định dạng chia sẻ. Trước khi sửa, đọc tài liệu Wrapped đúng chủ đề và kiểm tra tác động chéo giữa Android app, `cloudflare-worker` và `cloudflare-ai-worker`.
- **Rankings và Elo nhóm**: bảng cá nhân kiểu BWF được tính trong app từ lịch sử trận đơn/đôi; Elo trong nhóm là hệ thống riêng dựa trên trận nhóm được xác nhận ở backend. Không gộp hai hệ thống hoặc thay quy tắc tính điểm, thứ tự, lọc hay tie-break nếu prompt không yêu cầu.
- **AI trong Stats / AI reports**: request đi từ app qua API/gateway riêng, có xác thực phiên, giới hạn sử dụng, lựa chọn nhà cung cấp và dữ liệu báo cáo. Giữ kiểm tra account trước/sau request, quyền Pro khi áp dụng, phạm vi dữ liệu gửi đi, timeout, quota và tính bền vững của báo cáo đã lưu. Không gọi provider thật hoặc sửa secret/deploy nếu chưa được yêu cầu.
- **Subscriptions / Tonser Pro**: trạng thái mua đi qua Google Play/RevenueCat nhưng quyền lợi được backend xác nhận và đồng bộ; có cache, retry bằng WorkManager, webhook và grant/referral. Không tự cấp quyền chỉ từ UI/cache hay chỉ sửa một nửa app/backend. Bất kỳ thay đổi nào với entitlement, purchase, restore, referral hoặc webhook phải được theo từ đầu đến cuối và giữ hành vi khi mạng lỗi.
- **Backend, backup và dữ liệu người dùng**: API/auth, profile, avatar, cloud backup/restore, tombstone xóa dữ liệu, notification và các route có thể ảnh hưởng nhiều tài khoản. Giữ xác thực, phân quyền, idempotency, giới hạn request và tương thích phiên bản. Migration/schema/API thay đổi phải có rollout tương thích ngược và không sửa dữ liệu live nếu chưa được cho phép.

## Design system và đa ngôn ngữ

- Trước khi làm UI mới hoặc sửa giao diện, xem trực tiếp màn hình và design system hiện tại của Tonser. Giữ cùng ngôn ngữ hình ảnh: tối giản, hiện đại, sạch, bo góc và chuyển động đúng mức; không tự thiết kế lại các màn khác ngoài prompt.
- **Bảng màu thương hiệu chỉ trắng và đen**, dùng các sắc độ xám trung tính để phân tầng nền, bề mặt, đường viền và chữ. Không tự thêm màu thương hiệu/accent như xanh dương, tím, vàng, cam hoặc màu Material mặc định; không bật dynamic color làm giao diện đổi theo wallpaper. Dùng token màu từ theme Tonser thay vì hardcode màu trong composable.
- Chỉ dùng accent **xanh lá và đỏ** khi một trạng thái cần phân biệt rõ thắng/thua hoặc nội dung đối lập tương tự trong Matches/H2H. Dùng token trạng thái có sẵn và có ý nghĩa; không dùng hai màu này để trang trí. Trạng thái hòa giữ trung tính. Màu không được là dấu hiệu duy nhất: kèm nhãn/icon/trạng thái có nội dung và bảo đảm tương phản. Không thêm màu accent thứ ba.
- Mọi giao diện phải hoàn chỉnh ở cả **Light Mode lẫn Dark Mode** cùng task. Dùng màu semantic theo theme, kiểm tra tương phản, chữ phụ, disabled, pressed, error và system bars ở cả hai chế độ; không làm một chế độ xong rồi để chế độ kia đảo màu sơ sài.
- Font thương hiệu là **Urbanist**, đã có trong `res/font` và `UrbanistFontFamily`. Tái sử dụng cấu hình typography hiện tại. Với script mà Urbanist không có glyph, giữ fallback hệ thống dễ đọc; không để mất dấu hoặc ô vuông ký tự.
- Icon trong UI chỉ dùng **Phosphor Icons**, ưu tiên bộ ánh xạ trong `ui/theme/TonserIcons.kt`. Cấm emoji và icon giả bằng ký tự Unicode trong UI, string, notification hoặc nội dung mới. Không đưa emoji vào app để thay icon.
- Components mới phải theo Compose/Material 3 hiện có và tài liệu Android chính thức. Khi chọn component hoặc API, tra hướng dẫn hiện hành, deprecation/migration và release notes chính thức; sau đó xác nhận API ổn định đó tương thích Compose BOM/dependency đang dùng trong repo. “Mới nhất” không có nghĩa tự nâng dependency hay opt-in API experimental; chỉ đổi dependency khi thực sự cần và trong phạm vi yêu cầu. Giữ component nhất quán với style Tonser thay vì dùng nguyên màu mặc định của Material.
- **Localization làm ngay cùng lúc với feature**, không để lại cho task sau. `AppLanguage.entries` trong `AppLanguage.kt` là danh sách chuẩn các ngôn ngữ app hỗ trợ (hiện có 36). Mọi nội dung mới phải hoàn chỉnh ở tất cả locale này trong đúng catalog/nguồn dịch của repo, bao gồm cả validation và empty/loading/error/success/permission/paywall/onboarding text, accessibility label, widget/notification và nội dung export/share nếu feature có các bề mặt đó.
- Dùng cơ chế localization sẵn có (`words(...)`, translation catalogs hoặc Android resources theo đúng màn hình); không hardcode chỉ tiếng Anh. Nếu dùng Android resources, giữ key parity giữa `values/strings.xml` và `values-vi/strings.xml`. Catalog dịch dự phòng sang English không được xem là bản dịch hoàn tất cho tính năng mới.
- Tính đến độ dài chuỗi, placeholder, số nhiều, ngày/số theo locale và hướng RTL cho Arabic, Persian, Urdu. Giữ tên riêng, score, đơn vị và placeholder đúng nghĩa. Kiểm tra localization hiện có; `LocalizationParityTest` kiểm tra parity resource English/Vietnamese, nhưng tự nó không chứng minh mọi catalog cho đủ 36 locale.
- Kiểm tra UI ở cả hai theme và các ngôn ngữ có chuỗi dài/RTL liên quan để tránh tràn, cắt chữ, chồng lấn hoặc làm sai thứ tự nội dung.

## Accessibility

- Accessibility là tiêu chí hoàn tất của mọi UI mới hoặc UI được sửa trong phạm vi task. Ưu tiên component Compose/Material có semantics và hành vi hỗ trợ accessibility sẵn; với component tùy chỉnh, bảo đảm TalkBack nhận được vai trò, tên, trạng thái và hành động chính xác. Icon-only control cần nhãn có nghĩa đã localization; icon trang trí không được làm nhiễu nội dung TalkBack.
- Vùng tương tác cảm ứng nên đạt tối thiểu **48 × 48 dp**; không thu nhỏ vùng bấm chỉ để khớp hình vẽ của icon. Giữ thứ tự focus/đọc tự nhiên, gom semantics cho component nhiều phần khi phù hợp và không ẩn điều khiển có thể tương tác khỏi accessibility services.
- Tôn trọng cỡ chữ hệ thống: kiểm tra chữ lớn, chuỗi dịch dài và RTL để nội dung/điều khiển không bị cắt, chồng lấp hay mất khả năng thao tác. Giữ tương phản dễ đọc ở cả Light/Dark Mode và không dùng màu làm dấu hiệu duy nhất cho kết quả/trạng thái.
- Dùng tài liệu Android chính thức về [Compose accessibility](https://developer.android.com/develop/ui/compose/accessibility), [semantics](https://developer.android.com/develop/ui/compose/accessibility/semantics) và [kiểm tra accessibility](https://developer.android.com/develop/ui/compose/accessibility/testing). Kiểm tra semantics/layout bằng công cụ hoặc test sẵn có; khi thiết bị hoặc môi trường không hỗ trợ kiểm tra TalkBack thực tế, nói rõ giới hạn đó. Không yêu cầu người dùng cài/cấu hình công cụ debug chỉ để thay agent kiểm tra.

## Haptic, predictive back và system bars

- Tính haptic vào tính năng ngay từ đầu. Mọi **tương tác rời rạc có chủ ý** cần phản hồi phù hợp, kể cả nút nhỏ, icon button, tab, chip, segmented control, toggle, picker, chọn item, mở/đóng sheet và kết quả lưu/xóa. Dùng `LocalTonserHaptics.current` cùng engine hiện có trong `TonserHaptics.kt`; không tự tạo hệ haptic riêng hoặc gọi Vibrator trực tiếp từ feature.
- Chọn đúng một phản hồi nhỏ cho mỗi lần tương tác: `click()` cho thao tác thường, `tick()` cho bước vi mô rời rạc, `selection()` cho đổi lựa chọn, `success()`/`warning()` cho kết quả, `impact()` chỉ cho hành động chính nếu thật sự hợp. Giữ cảm giác mảnh, ngắn và tinh tế như các màn hiện có. **Mỗi event tối đa một nhịp**; cấm double/triple pulse, pattern nhịp, rung kéo dài hoặc haptic thô/mạnh. Tránh bắn haptic đồng thời từ component mặc định và callback tùy chỉnh.
- Haptic phải theo đúng thay đổi trạng thái, không bắn lại khi recomposition, animation frame, request đang loading hoặc thao tác không thành công trước khi có kết quả. Không rung liên tục theo từng pixel cuộn/kéo; chỉ cân nhắc tick ở nấc chọn rời rạc và theo đúng pattern hiện có. Tôn trọng công tắc haptic của app, rate limit và khả năng thiết bị.
- Màn hình mới có luồng quay lại phải tích hợp **Predictive Back có progress tương tác**, không chỉ xử lý sự kiện back sau khi gesture kết thúc. Tái sử dụng `TonserPredictiveBackHandler` và visual modifier trong `TonserTransitions.kt`, đồng bộ progress gesture với chuyển động của screen; gesture hủy phải trả screen về trạng thái ban đầu và không đổi route.
- Chuyển cảnh khi mở/đóng screen mới phải khớp pattern Settings ↔ Matches hiện tại: cùng hướng, easing, thời lượng, độ trượt/parallax và cách screen trước/sau phối hợp. Xem `MainActivity.kt` và `tonserPureHorizontalSlideTransition(...)` làm chuẩn; không tự thay bằng fade mặc định, transition framework khác hoặc một animation chỉ chạy sau khi back xong. Chỉ topmost route được bắt back. Không thêm `BackHandler` chặn gesture nếu `TonserPredictiveBackHandler` phù hợp.
- Mọi screen mới phải giữ edge-to-edge của app: status bar và navigation bar Android trong suốt, icon hệ thống đúng tương phản, phần nền/scrim của app nối liền nội dung như các screen hiện có. Activity và quyền sở hữu system bars đang ở `MainActivity.kt`/`SystemBarAppearance.kt`; screen con đăng ký nền khi cần qua cơ chế dùng sẵn. Không gọi `enableEdgeToEdge`, đổi màu/cờ system bar hoặc tự tạo nền system bar riêng trong screen con.
- **Inset và scroll container là chi tiết dễ làm giao diện bị cắt.** Trên Matches, header là item đầu tiên của `LazyColumn`, tự nhận `statusBarsPadding()` và cuộn cùng danh sách. Cách đặt inset trong vùng cuộn này giúp nền/gradient chạy xuyên qua status bar mà header vẫn có khoảng an toàn. Khi screen mới có nội dung cuộn, đặt top inset đúng vào header/item đầu tiên trong scroll container theo mẫu tương ứng; không bọc cả screen/list bằng `safeDrawingPadding()` hay `statusBarsPadding()` khiến nội dung bị cắt khỏi vùng system bar hoặc mất hiệu ứng edge-to-edge.
- Tính bottom inset vào đúng scroll container/list content và vị trí app bottom navigation theo bố cục screen đó, để item cuối không nằm dưới system navigation bar hoặc floating nav. Inset phải được tiêu thụ đúng một lần; tránh cộng `Scaffold.innerPadding`, `navigationBarsPadding` và list `contentPadding` trùng lặp. Không sao chép con số padding của Matches một cách máy móc. Với keyboard, xử lý IME inset theo cấu trúc hiện tại, không cộng `imePadding()` lần nữa nếu parent đã xử lý.
- Khi thêm màn hình, kiểm tra thực tế cả status bar, navigation bar (gesture và 3-button nếu có), scroll đến item đầu/cuối, bàn phím khi có input, back gesture hoàn tất/hủy và chuyển cảnh light/dark. Nếu không có thiết bị/emulator, kiểm tra cấu trúc inset/transition trong code và nói rõ phần runtime chưa được xác minh.

## Kiểm chứng và phát hành

- Đọc kiểm tra sẵn có và chạy kiểm chứng tập trung vào hành vi vừa đổi khi phù hợp. Với luồng Android phụ thuộc WebView, MediaStore, Billing, notification hoặc lifecycle, phân biệt rõ kiểm tra thuần mã với kiểm tra trên emulator/thiết bị. Không bịa bằng chứng; nếu không có thiết bị, nói rõ.
- Sau khi đổi mã Android, làm đầy đủ ARW. Chỉ checkpoint các tệp thuộc task; không đưa thay đổi có sẵn, credential, keystore hoặc artifact ngoài phạm vi vào commit. Theo đúng keystore Tonser trong workspace và ngưỡng/phương thức giao file do ARW chỉ định.
- **Keystore ký Tonser bắt buộc** là `C:\Users\Admin\AndroidStudioProjects\Tonser\HKM Keystore`, nằm ngay trong root workspace Tonser. Có các tệp khác cũng tên `HKM Keystore`; tuyệt đối không dùng keystore được ARW cấp máy nhắc tới tại `D:\Downloads\Web Projects\HKM Keystore`, cũng không dùng bản ở `C:\Users\Admin\AndroidStudioProjects\Keystore`. Luôn xác minh đường dẫn keystore trước khi ký và kiểm tra chứng thư APK khớp với keystore trong workspace Tonser.
- Sau khi sửa Worker hoặc website, chỉ chạy kiểm tra cục bộ phù hợp. Deploy/publish là hành động riêng; cần prompt hoặc quyền đã cấp rõ ràng.
- Task phát hành chỉ hoàn tất khi mọi bước ARW áp dụng đã thành công. Nếu build, chữ ký, kiểm tra hoặc giao APK thất bại, nêu chính xác bước và lỗi; không báo đã phát hành/giao thành công.

## Báo cáo cho người dùng

Nói bằng tiếng Việt dễ hiểu: đã đổi gì, vì sao cần đổi, đã kiểm tra thế nào, phần nào chưa thể xác minh và trạng thái release/giao APK. Dẫn liên kết file khi phù hợp. Không dùng thuật ngữ nội bộ thay cho giải thích ngắn gọn; không tuyên bố chắc chắn quá bằng chứng.

## Tài liệu dự án

- Đọc `references/architecture.md` để định vị các module và vùng dữ liệu quan trọng.
- `docs/README.md` là mục lục tài liệu sản phẩm; xem hướng dẫn tính năng liên quan.
- `handoff.md` có thể chứa cuộc điều tra đang diễn ra. Đối chiếu mọi ghi chú với code, Git history và báo cáo mới nhất.
- `.agents/skills/app-builder/SKILL.md` và `.agents/skills/ARW/SKILL.md` là hai skill phải đọc trong mỗi task Tonser.
