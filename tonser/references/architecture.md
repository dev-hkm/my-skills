# Bản đồ codebase Tonser

Tài liệu này ghi lại cấu trúc đã được đọc trong workspace Tonser để agent định vị nhanh trước khi sửa. Tệp nguồn hiện tại luôn là sự thật cuối cùng; hãy mở lại mã và docs liên quan vì codebase thay đổi theo thời gian.

## Sản phẩm và công nghệ

- Ứng dụng chính: `app/`, Android, Kotlin, Jetpack Compose, package `com.hkm.tonser`.
- API/backend chính: `cloudflare-worker/`, TypeScript chạy trên Cloudflare Workers, có D1, R2, cron/queue và các luồng auth, backup, profile, group, tournament, release, referral, subscription, thông báo, AI.
- Gateway AI: `cloudflare-ai-worker/`, TypeScript Worker riêng cho AI performance report và Wrapped story/voice; có Durable Object cho quota.
- Website: `tonser-landing-site/` và `tonser-privacy-site/`.
- Thư viện Android khai báo tại `app/build.gradle.kts`; endpoints mặc định được cấu hình trong BuildConfig từ Gradle/environment/local properties. Không in giá trị cấu hình riêng tư khi khảo sát.

## App Android

- `MainActivity.kt` là điểm vào và chứa kết nối nhiều luồng cấp app: auth state, điều hướng Compose, state trận đấu, các màn chính, backup và cập nhật UI theo dữ liệu lưu. Hãy xác định đúng composable/repository trước khi sửa; tránh refactor tệp này trong task tính năng nhỏ.
- `TonserConfig.kt` định nghĩa `MatchRecord` và các cấu hình/model chung; các domain model khác nằm cạnh tính năng tương ứng, ví dụ `TournamentScreen.kt`, `CourtBillModels.kt`, `auth/PlatformModels.kt` và các model Wrapped.
- Nhiều dữ liệu cốt lõi được lưu JSON bằng Gson trong `SharedPreferences`, có khóa theo account ID; ví dụ trận `tonser_data_<userId>`, giải đấu `tour_data_<userId>`, chi tiêu `spending_data_<userId>`. Court bills dùng `CourtBillRepository.kt` riêng. Không đổi khóa, schema JSON, ID, null/default semantics hoặc cách merge nếu chưa truy toàn bộ đường đọc/ghi/backup/restore.
- Auth/API nằm trong `auth/`: `AuthRepository.kt`, `TonserApi.kt`, `SessionStore.kt`, `BackupRepository.kt`, `BackupDataMerger.kt`, `BackupDeletionStore` và cầu nối đọc dữ liệu Firebase cũ. Firebase là đường nhập backup cũ; không biến bridge read-only thành nguồn ghi mới.
- Backup chạy qua `CloudBackupWorker.kt` và `BackupRepository`; có snapshot, hash, retry, thay đổi trong lúc sync và tombstone xóa. Không làm mất tombstone hoặc ghi đè dữ liệu vừa đổi trong lúc request đang chạy.
- UI và logic lớn phần lớn ở root package; các nhóm chuyên biệt ở `auth/`, `export/`, `subscription/`, `wrapped/`, `widget/`, `update/`, `richcontent/`, `ui/`.

## Design system, theme và localization

- Theme Compose ở `ui/theme/Theme.kt`, `Color.kt`, `Type.kt`; đây là palette Material 3 trắng/đen với xám trung tính và theme Light/Dark riêng. Có test khóa màu primary/background ở `app/src/test/java/com/hkm/tonser/ui/theme/TonserColorSchemeTest.kt`.
- `TonserColors` trong `TonserConfig.kt` là bộ màu legacy được một số màn dùng; nó chứa các token xanh/đỏ và warning cũ. Extension `TonserColors.primary` đã deprecated và trả về màu xanh thắng trận. Không dùng `TonserColors.primary` cho accent chung và không bê palette legacy đầy màu vào UI mới; chọn token trung tính đúng ngữ cảnh hoặc `TonserColors.accent` nếu màn đó dùng đúng bộ này.
- Tông thương hiệu là trắng/đen và các cấp xám trung tính. Không coi token màu cũ là giấy phép thêm màu mới. Kiểm tra comment/design token hiện tại trước khi sửa. Xanh lá/đỏ chỉ dùng cho tương phản trạng thái thắng/thua hoặc use case đối lập thật sự; trạng thái hòa trung tính.
- Không dùng màu động từ wallpaper cho UI Tonser. Các màn có token màu riêng phải xử lý riêng light/dark thay vì giả định một bộ màu dùng cho cả hai.
- Typography ở `ui/theme/Type.kt`, font khai báo bằng `UrbanistFontFamily` trong `TonserConfig.kt`; font files có trong `app/src/main/res/font/`. Giữ Urbanist làm font chính và xác minh system fallback với locale/script mà font thiếu glyph.
- `ui/theme/TonserIcons.kt` là bộ icon tập trung, map tới thư viện Phosphor (`com.adamglin:phosphor-icon`). Dùng bộ này trước khi thêm ánh xạ mới; không thêm emoji, Material icon hoặc ký tự Unicode để làm icon.
- Components hiện dùng Compose Material 3. Version Compose/Material đang được chọn qua `gradle/libs.versions.toml` và `app/build.gradle.kts`; trước khi dùng API mới, đọc tài liệu Android chính thức và đối chiếu version đang khóa. Không tự nâng dependency để bắt kịp API mới.
- Localization tập trung ở `AppLanguage.kt`, `ManualLocaleTranslationCatalog.kt`, `GeneratedAppTranslations.kt` và resource XML. `AppLanguage.entries` là nguồn chuẩn; tại thời điểm khảo sát repo có **36 locale** (English, Vietnamese và các locale khác). Dùng các helper `words(...)`/formatter đúng context; hàm đó có thể fallback về tiếng Anh nếu catalog chưa có câu, nên fallback không chứng minh bản dịch đã đầy đủ.
- Android resource English/Vietnamese phải giữ parity; `LocalizationParityTest.kt` kiểm tra key/placeholder parity hai resource catalog đó. Test này không kiểm tra đủ mọi phrase trong các catalog 36 locale. Khi thêm tính năng, kiểm tra và cung cấp bản dịch cho mọi `AppLanguage.entries`; chú ý RTL cho Arabic, Persian, Urdu, font fallback, độ dài chuỗi và formatter địa phương.

## Haptic, back gesture, transition và edge-to-edge

- `TonserHaptics.kt` định nghĩa engine/context-local `LocalTonserHaptics` và các mức `click()`, `tick()`, `selection()`, `impact()`, `success()`, `warning()`. Engine đã có haptic preference, rate limit và fallback theo khả năng thiết bị. Hãy tái sử dụng nó, một nhịp cho một tương tác; không tạo waveform/haptic engine riêng. `tonserScrollHaptics(...)` hiện được cố ý vô hiệu trên danh sách chính để không làm mất quán tính cuộn tự nhiên; không gắn rung vào mọi pixel cuộn.
- `TonserTransitions.kt` là nơi định nghĩa `TonserPredictiveBackHandler`, `tonserPureHorizontalSlideTransition`, `tonserConnectedScreenTransition` và visual modifier predictive back. Dùng helper hiện có thay vì tự xử lý bằng back handler chỉ chạy sau khi gesture kết thúc.
- Route chính nằm trong `MainActivity.kt`. Khi Settings quay về tab trước/Matches, `TonserPredictiveBackHandler` cập nhật `predictiveBackProgress`; nội dung đang ở route Settings/Profile/Report/Wrapped áp dụng `tonserPredictiveBackSlideVisual`, còn `AnimatedContent` dùng `tonserPureHorizontalSlideTransition` cho route có tab >= 5. Đây là mẫu chuẩn để screen mới khớp cảm giác Settings → Matches; kiểm tra route và state hiện tại trước khi cắm handler để chỉ route trên cùng nhận back.
- Predictive handler thu thập progress gesture, cong nhẹ đường progress, gọi route callback khi gesture hoàn tất và đặt progress về 0 trong `finally` nếu bị hủy. Giữ cancellation, route state và transition đồng bộ; không biến gesture hủy thành điều hướng hoặc để screen mắc lại trạng thái transform.
- Activity chính gọi `enableEdgeToEdge()` trong `MainActivity.onCreate`. `SystemBarAppearance.kt` cùng `TonserSystemBars(...)` sở hữu cấu hình system bars, icon tương phản light/dark và nền do screen đăng ký; `SystemBarBackground(...)` là điểm đăng ký nền. Root `MainActivity.kt` vẽ `PremiumTopBarScrim` và `PremiumSystemBarScrim`, app bottom navigation là floating overlay với `navigationBarsPadding()`.
- **Nguyên nhân cắt nội dung liên quan scroll/insets trong pattern Matches:** `HomeScreen` đặt header làm item đầu trong `LazyColumn`; chính header đó gọi `statusBarsPadding()` rồi cuộn cùng danh sách. Không đặt top inset lên parent ngoài list để toàn bộ scroll area bị đẩy xuống/cắt khỏi nền system bar. Các màn có fixed header, dialog hoặc layout khác có thể có pattern khác; đọc đúng implementation tương ứng trước khi áp dụng.
- Bottom nav của app khác navigation bar Android. Root vẽ scrim và floating pill; list cần khoảng trống cuối đủ để item cuối không bị app nav/system nav che. Áp inset đúng một lần trong `contentPadding`/container theo pattern thật của screen; không copy `150.dp` của Matches một cách máy móc, không chồng safe-drawing/system-bar padding lên parent/list, và không dùng đồng thời nhiều cơ chế padding gây gap kép.
- Tonser có test policy transition tại `ScreenTransitionPolicyTest.kt`, adaptive layout tại `TonserAdaptiveLayoutTest.kt`, và UI/instrumentation tests cho một số screen. Kiểm tra test đang có trước khi sửa behavior; các test policy không thay thế kiểm chứng gesture/inset trên thiết bị.
- Khi làm screen/inset, đọc local `.agents/skills/edge-to-edge/SKILL.md` và adaptive guidance phù hợp; chúng có chi tiết về tránh inset bị consume hai lần, list `contentPadding`, IME và system bar contrast.
- Tài liệu Android chính thức cần tra theo nhu cầu và API hiện hành: [Compose Material 3](https://developer.android.com/develop/ui/compose/designsystems/material3), [adaptive layouts](https://developer.android.com/develop/ui/compose/layouts/adaptive), [Compose accessibility](https://developer.android.com/develop/ui/compose/accessibility), [Android localization](https://developer.android.com/guide/topics/resources/localization), [Resources in Compose](https://developer.android.com/develop/ui/compose/resources), [Predictive Back in Compose](https://developer.android.com/develop/ui/compose/system/predictive-back), [Predictive Back setup](https://developer.android.com/develop/ui/compose/system/predictive-back-setup), [Compose window insets](https://developer.android.com/develop/ui/compose/system/insets), [Haptics design principles](https://developer.android.com/develop/ui/views/haptics/haptics-principles) và [Haptic feedback APIs](https://developer.android.com/develop/ui/views/haptics/haptics-apis). Tài liệu là hướng dẫn Android; behavior và visual cuối vẫn phải khớp design system Tonser.

## Các tính năng cần đọc theo đúng đường đi

### H2H và các export

- Mã chính: `export/H2HExportPreviewSheet.kt`, `export/H2HImageRenderer.kt`, `export/H2HPngWriter.kt`, template/model files trong `export/`, cùng `SafeIntentLauncher.kt` và FileProvider config khi liên quan.
- Android test coverage hiện có các test ở `app/src/test/java/com/hkm/tonser/export/` (model, PNG writer, template regression, brand/signature) và UI/runtime test tương ứng nếu có.
- H2H export gồm nhiều giai đoạn riêng: chuẩn bị HTML/template/avatar, WebView render/capture, PNG encode/write, lưu/chia sẻ. Test về dimensions/template không chứng minh WebView capture hay share sheet.
- Đọc `docs/features/h2h/` và toàn bộ handoff liên quan. `handoff.md` hiện ghi một chuỗi hồi quy production cho H2H export: một số bản build/test thành công nhưng lỗi export hoặc ảnh mờ vẫn được người dùng báo sau khi cài. Xem đây là bằng chứng lịch sử và yêu cầu xác minh cập nhật; không lấy ghi chú cũ làm bằng chứng trạng thái hiện tại.

### Wrapped

- Android code trong `wrapped/`: screen, narrative/analytics, schedule/worker, store, premium chapters, reveal/morph/motion, audio và share/export.
- `WrappedStore.kt` giữ snapshot và edition theo user ID trong SharedPreferences; edition `ready` có quy tắc giữ dữ liệu đã cache. Không xóa cache/đổi định dạng mà chưa hiểu sync và playback.
- Backend edition/API nằm trong `cloudflare-worker/src/wrapped-editions.ts`; AI narrative/voice nằm trong `cloudflare-ai-worker/src/wrapped-story.ts` và `wrapped-voice.ts`.
- Docs và kế hoạch nhiều phiên bản ở `docs/features/wrapped/` và `docs/superpowers/specs|plans/`. Đọc đúng chủ đề; không xem mọi tài liệu lịch sử là trạng thái code hiện tại.
- Test Android ở `app/src/test/java/com/hkm/tonser/Wrapped*Test.kt`, runtime tests trong `app/src/androidTest/java/com/hkm/tonser/wrapped/`; Worker tests ở `cloudflare-worker/test/wrapped-editions.test.ts` và các test AI tương ứng.

### Rankings và Elo

- `RankingScreen.kt` chứa `calculateRankings(...)`: bảng xếp hạng cá nhân kiểu BWF được suy ra trong app từ lịch sử trận đơn/đôi và dữ liệu giải đấu; sort, tie-break và cách nhận diện tên ảnh hưởng đến thứ hạng.
- `RankingCalculationTest.kt` kiểm tra tính toán standings cá nhân.
- Elo nhóm Tonser là sản phẩm khác: trận nhóm cần xác nhận và phép tính/ghi nhận phía backend; tham khảo `cloudflare-worker/src/elo.ts`, `GroupsScreen.kt`, `GroupRankingInsights.kt`, platform routes/models và `cloudflare-worker/test/elo.test.ts`/group tests.
- Không nhầm BWF-style personal rankings với Elo nội bộ nhóm hoặc bảng tournament.

### Stats AI / performance report

- Android: `StatsDashboardScreen.kt`, `PerformanceReportScreen.kt`, `PerformanceAnalytics.kt`, `PerformanceDossierModels.kt`, `PerformanceReportIntegrity.kt`, `AuthRepository.createPerformanceReport(...)` và các API model trong `auth/TonserApi.kt`.
- API Worker xử lý một số route AI report; gateway riêng tại `cloudflare-ai-worker/src/index.ts` xác thực session qua Tonser API, kiểm soát quota và gọi provider theo cấu hình. Dữ liệu report/save có thể ở app-local theo account; xem docs `docs/features/performance/AI_PERFORMANCE_REPORT_BACKEND.md`.
- Giữ request ID, auth/account checks, giới hạn body/số trận/token, timeout/quota, quy tắc notes opt-in, error fallback và các report đã lưu. Không gửi dữ liệu người dùng tới endpoint/provider mới nếu prompt không yêu cầu.

### Subscription / Pro

- Android: `subscription/SubscriptionManager.kt`, `ProEntitlementCachePolicy.kt`, `SubscriptionSyncWorker.kt`, paywall và restore purchase UI.
- API: `cloudflare-worker/src/subscription-entitlements.ts`, referral grant logic trong `referral-codes.ts`, webhook và subscription routes trong `src/index.ts`; các D1 schema/migration và tests cùng thư mục Worker.
- Luồng có Google Play/RevenueCat purchase state, backend entitlement, cache/offline policy, restore, webhook và worker retry. Đọc cả client lẫn backend/test/docs liên quan trước khi đụng tới quyền Pro. Không suy ra quyền lâu dài chỉ từ trạng thái hiển thị ở UI.

## Test và tài liệu định vị

- Android unit tests: `app/src/test/java/com/hkm/tonser/`; UI/instrumented tests: `app/src/androidTest/java/com/hkm/tonser/`.
- Worker tests và scripts được khai báo trong `cloudflare-worker/package.json` và `cloudflare-ai-worker/package.json`; đọc script hiện có trước khi chạy.
- `docs/README.md` là mục lục tài liệu. H2H, Wrapped, performance, tournaments, auth, backup và update có hướng dẫn riêng.
- `handoff.md` là ghi chú bàn giao có thể chứa yêu cầu/bug report lịch sử. Đọc trước khi sửa khu vực được nhắc đến, nhưng xác minh trạng thái trong code, commits và dữ liệu runtime hiện tại.
