# Thêm Ads (hệ thống Unicorn)

**Kích hoạt khi:** chủ dự án nói "Thêm Ads", "gắn quảng cáo", "làm ads như Tesla Roadster".
**Áp dụng cho:** project Unity của chủ dự án (Android trước). Nguồn chuẩn là game Tesla Roadster.

## Hệ thống gồm gì

- **AppLovin MAX** là mediation chính: interstitial, rewarded, banner, app open.
- **AdMob native ads**: app open, endcard sau interstitial và sau rewarded, banner. Native được thử trước, MAX là dự phòng.
- **UMP** hỏi consent ở splash. **Firebase Remote Config** chỉnh số. **AppsFlyer + Firebase Analytics** ghi doanh thu.
- Lớp "Unicorn" là namespace `Unicorn` trong thư mục `Assets/_SDK` (Tesla Roadster không có thư mục tên `Assets/Unicorn`). Lớp này nằm trong Assembly-CSharp.

## Bộ kit

- Nằm ở `D:\TrungNN\Tesla Roadster\Tesla Roadster\production\handoff\unicorn-ads-kit\` (đóng gói 08/12/2026, chưa commit vào repo nào):
  - `UnicornAds-Kit.zip` (8,8 MB): SDK, code mẫu phía game, tài liệu, prompt.
  - `UnicornAds-Firebase-12.10.0.zip` (84 MB): chỉ cần khi project chưa có Firebase.
  - `PROMPT-THEM-ADS.md`, `ADS-UNITS.md`: bản ngoài zip để gửi kèm.
- Trong kit, đọc theo thứ tự: `ADS-UNITS.md`, `PROMPT-THEM-ADS.md`, `docs/SPLASH-SCENE.md`, `docs/QUY-TAC-ADS.md`.
- Kit không chứa ID hay khoá nào; chúng đã được thay bằng chỗ trống dạng `__TÊN__`.

Nếu kit mất, dựng lại từ repo Tesla Roadster: chép `Assets/_SDK`, `Assets/Native Ad`, `Assets/MaxSdk`, `Assets/GoogleMobileAds`, `Assets/AppsFlyer`, `Assets/Plugins/UniRx`, `Assets/Plugins/iOS`, `Assets/Plugins/Android/GoogleMobileAdsPlugin.androidlib`, `Assets/Plugins/Android/googlemobileads-unity.aar`, `Packages/Vendor/*.tgz` (giữ `.meta`); code mẫu từ `Assets/RoadsterAds`, `Assets/0 Tesla Roadster/Ads`, các tệp `Ad*.cs` và `RewardedAdService.cs` trong `Assets/0 Tesla Roadster/UI`, `Editor/UnicornSplashAdsBuilder.cs`, scene `Assets/Scenes/splash_main.unity`. Sau đó xoá ID theo danh sách ở mục "Quy tắc bắt buộc".

## Các bước

1. **Hỏi trước, chưa sửa gì.** Hỏi chủ dự án đã có những ad unit nào và bảo dán nguyên văn danh sách team ads gửi. Tự đối chiếu với bảng trong `ADS-UNITS.md`, đưa lại bảng "loại ad → ID → tệp" để chủ dự án xác nhận. Hỏi thêm: package name, `google-services.json`, AppsFlyer dev key, scene splash, các điểm cần ad, đã có No Ads chưa.
2. **Khảo sát project:** phiên bản Unity, code game có asmdef không, đã có SDK ads, Firebase, AppsFlyer, UniRx, External Dependency Manager chưa.
3. **Chép `UnityProject/` của kit** vào gốc project, giữ đường dẫn và `.meta`. Khai báo hai gói `.tgz` trong `Packages/manifest.json` và hai gói `com.rocket.analytics*`.
4. **Firebase:** đặt `google-services.json`, thêm define `ENABLE_FIREBASE` cho Android.
5. **Điền ID** vào 7 tệp liệt kê ở mục 6 của `ADS-UNITS.md`, rồi tìm `__` để chắc không sót.
6. **Android:** bật ba gradle template tuỳ chỉnh, chạy Android Resolver → Force Resolve, đối chiếu với `reference/` trong kit.
7. **Dựng scene splash** (scene số 0): ba prefab `AdManager`, `GameService`, `NativeAdsManager` và object `Splash Ads` mang `UMPSdkManager` + script splash-ads của game. Splash của game chờ `ReadyForGame` rồi gọi `ShowStartupAd()` ngay trước khi cho gameplay hiện. Viết editor script dựng các object này để chạy lại được.
8. **Nối rewarded** qua một dịch vụ duy nhất gọi `UnicornAdManager.ShowAdsReward`. Không có ad thì hiện popup "ads not available".
9. **Đặt interstitial** qua `UnicornAdManager.ShowInterstitial`, cắm ba móc `InterCappingProvider`, `FirstInterGate`, `AppOpenHeldGate`, gọi `ResetCappingTimeAds()` khi ad đóng.
10. **Đồng bộ No Ads** sang `AdsHelper.GrantNoAdsPermanent()`.
11. **Banner:** chọn vị trí không che nút điều khiển, sửa trong `MaxMediationController.LoadBanner()`.
12. **Ghi tài liệu kịch bản ad** của game vào repo (mẫu: `design/ads-scenarios.md` của Tesla Roadster) và đưa chủ dự án danh sách khoá Remote Config cần tạo.

## Trình tự splash (phải đúng)

Consent (UMP) → chờ consent và Firebase + Remote Config, tối đa 11 giây → `NativeAdsMananger.Init()` → `UnicornAdManager.Init()` → chờ app open tối đa 10 giây (bỏ qua ở lần mở đầu và khi có No Ads) → `ReadyForGame` → splash gọi `ShowStartupAd()`: `LoadAds()` rồi hiện app open, native trước, MAX dự phòng → vào gameplay. Consent về trễ thì vẫn vào game, ads khởi động sau, không có app open lúc mở.

## Quy tắc bắt buộc

- Code game không gọi thẳng `MaxSdk` hay `MobileAds`; đi qua `UnicornAdManager`, `AdManager`, `NativeAdsMananger`.
- Không có ad ép trong lúc đang chơi căng, trong tutorial, trên màn "tap to play", hay đè lên popup, hội thoại, cutscene. Điểm đặt rơi vào lúc đó thì chờ khung hình rảnh, quá 20 giây thì bỏ.
- Interstitial hiện ngay chỉ ở chỗ màn hình đổi. Chỗ người chơi vẫn ở trong game thì có màn báo nghỉ khoảng 0,5 giây trước.
- Lần mở đầu tiên không có ad ép trong khoảng đầu (Tesla Roadster: 180 giây chơi).
- No Ads tắt mọi ad ép, giữ rewarded.
- Trên máy thật không bao giờ trao thưởng khi ad không chạy. Mọi nút rewarded dùng chung một nhãn và một icon.
- Giãn cách giữa hai ad toàn màn hình tính cả từ lúc ad bắt đầu và lúc ad đóng; rewarded cũng khởi động giãn cách.
- Mọi con số là cấu hình Remote Config có mặc định trong code.
- Không đổi tên, di chuyển hay sửa GUID trong `Assets/_SDK`, `Assets/Native Ad`, `Assets/MaxSdk`, `Assets/GoogleMobileAds`. Giữ đủ thư mục adapter trong hai thư mục `Mediation/` (MAX 17, AdMob 9).
- **Không ghi ID, SDK key, dev key hay mật khẩu keystore vào bộ não** (repo công khai). Khi gửi kit cho người khác, xoá: MAX SDK key và ad unit trong `MaxMediationController.cs`, `AppLovinSettings.asset`; AdMob App ID trong `GoogleMobileAdsSettings.asset` và `GoogleMobileAdsPlugin.androidlib/AndroidManifest.xml`; unit native trong `NativeAdsManager.prefab`; AppsFlyer dev key trong `GameService.cs`; package name, keystore và khoá IAP trong `RocketConfig.cs`. Không gửi `google-services.json` và keystore.
- Lớp Unicorn nằm trong Assembly-CSharp. Code game có asmdef thì không gọi thẳng được: game khai báo interface, một lớp cầu nối trong Assembly-CSharp hiện thực chúng (mẫu: `UnicornRoadsterBridge`).

## Cách kiểm đã làm đúng

- Biên dịch sạch; scene splash không có script thiếu.
- Chạy từ splash trong Editor: vào được gameplay, không exception từ lớp ads; nút rewarded trao thưởng (Editor không có ad thật).
- Không còn chuỗi `__` trong các tệp cấu hình, trừ loại chủ dự án xác nhận chưa có.
- Build được APK hoặc AAB.
- Trên máy Android thật: consent hiện ở lần mở đầu; app open từ lần mở thứ hai và khi quay lại app; banner đúng chỗ; rewarded trao thưởng; interstitial đúng điểm đặt và tôn trọng giãn cách; tắt mạng thì nút rewarded ra popup. Lọc logcat tag `Unity`, tiền tố `[SplashAds]`, `[NativeAd]`, `[Ads]`.

## Lưu ý cho Cozy Wash (đề xuất, chưa kiểm)

- Cozy Wash dùng Built-in Render Pipeline và IMGUI. Lớp Unicorn không phụ thuộc render pipeline, nhưng popup "ads not available" và nút rewarded của Tesla Roadster là UGUI, nên phải viết lại bằng UI của Cozy Wash.
- Salon hiện chỉ mô phỏng rewarded ads. Khi gắn thật, thay phần mô phỏng bằng dịch vụ rewarded ở bước 8 và giữ hành vi mô phỏng cho Editor.
- Chưa biết Cozy Wash có scene splash, Firebase hay AppsFlyer chưa: khảo sát ở bước 2.
- Quảng cáo và mua bằng tiền thật ở Cozy Wash còn chờ chủ dự án quyết định riêng. Chưa được duyệt thì chưa làm.

## Lịch sử

- 08/12/2026 · Tesla Roadster · Chủ dự án yêu cầu đóng gói hệ thống ads thành zip kèm prompt để gửi người khác, và muốn Utroll học cách này cho Cozy Wash. Bài học viết từ việc đọc code và tài liệu của Tesla Roadster; Utroll chưa tự tay tích hợp kit vào một project thứ hai, nên các bước 3–11 chưa được chạy thử ở nơi khác.
