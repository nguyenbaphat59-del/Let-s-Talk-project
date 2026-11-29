# Góp ý của giảng viên và quá trình cải tiến

## 1. Góp ý ban đầu – Prototype 1

Trong buổi review Prototype 1, giảng viên ghi nhận nhóm có định hướng tốt và ý tưởng website rõ ràng. Tuy nhiên, giao diện và trải nghiệm chơi được đánh giá là còn quá đơn giản, chưa đủ hấp dẫn.

Góp ý chính tập trung vào hai mảng:

- **Giao diện người dùng:** Thiết kế hình ảnh cần được chăm chút hơn để tạo trải nghiệm đẹp mắt và cuốn hút hơn.
- **Trải nghiệm chơi:** Gameplay còn quá cơ bản và thiếu hứng khởi, có thể khiến người chơi thấy nhàm chán.

## 2. Cải tiến – Prototype 2

Dựa trên góp ý của giảng viên, nhóm chỉnh sửa prototype với trọng tâm là thiết kế hình ảnh và tương tác trong gameplay.

Các cải tiến gồm:

- Cải thiện thiết kế tổng thể, bố cục và bảng màu.
- Thêm hoạt ảnh và hiệu ứng hình ảnh để tương tác hấp dẫn hơn.
- Cải thiện cách chọn câu hỏi và luồng chơi.
- Tạo trải nghiệm thú vị và tương tác hơn cho người chơi.

## 3. Đánh giá lại

Sau khi trình bày Prototype 2, giảng viên cho rằng định hướng sau chỉnh sửa là chấp nhận được.

Góp ý này xác nhận các thay đổi đã giải quyết những vấn đề chính được nêu ở lần review đầu. Vì vậy nhóm tiếp tục phát triển dự án dựa trên định hướng prototype đã được chấp thuận.

## 4. Nhật ký góp ý (Task 5b — định dạng Report Template)

> Ghi lại mọi góp ý nhận được từ giảng viên và các nhóm review. Mục đã thực hiện cần liên kết commit/PR và có ảnh trước/sau (`docs/peer-review/screenshots/`). Mục không thực hiện phải nêu lý do.

| # | Góp ý | Nguồn | Quyết định | Lý do / Commit / PR |
|---|---|---|---|---|
| 1 | Giao diện của Prototype 1 quá đơn giản và chưa cuốn hút. | Giảng viên (review Prototype 1) | ✅ Đã thực hiện | Prototype 2 thiết kế lại lớp hình ảnh (kính mờ, gradient, hình mascot, hoạt ảnh). Commit `738ed76` |
| 2 | Gameplay quá đơn giản, chưa đủ hứng khởi. | Giảng viên (review Prototype 1) | ✅ Đã thực hiện | Bốn nhóm hoạt động tự động (Question Zone, Pick Your Fate, Random Event, Hot Seat), đoạn intro điện ảnh và hiệu ứng roulette (PRD v1.4). Commit `738ed76`, `a6bc8c3` |
| 3 | "chuyển trạng thái giữa các lượt chơi chưa có phản hồi tải trang rõ ràng" (#47, mục 2) | Nhóm Thai Tu Fashion (#47) | ✅ Đã thực hiện | Gameplay hiện thông báo đang tải kèm `aria-busy` khi bấm START TURN, chọn Fate và tải câu hỏi tiếp theo; sau 6 giây giải thích rằng máy chủ có thể đang thức dậy. PR #69 (merge commit `2c25d61`, commit `07271f4`), do M3 review và kiểm tra với throttling độ trễ 8000 ms |
| 4 | "Một số khu vực trên màn hình nhỏ còn hơi chật" và ưu tiên 1: bố cục trên thiết bị di động (#47, mục 2 và 3) | Nhóm Thai Tu Fashion (#47) | ⏸ Hoãn (chưa thực hiện) | Chưa kịp thực hiện trước hạn nộp 29/11/2026. Việc cần làm sau: tăng vùng bấm `.nav-link` lên khoảng 44 px, đặt cỡ chữ tối thiểu ở màn hình ≤599 px, kiểm tra ở 360 px và 390 px. Issue #47 giữ mở để theo dõi |
| 5 | "Đối chiếu thêm giữa repo và bản chạy live" (#47, mục 2) | Nhóm Thai Tu Fashion (#47) | ✅ Đã thực hiện | README ghi rõ Custom Deck chưa có trên bản live (PR #70, merge commit `1417b00`). Bảng đối chiếu wireframe ↔ giao diện thật nằm ở README mục Task 2(a); biên bản duyệt thiết kế ở `docs/meetings/2026-11-06-design-review.md` (PR #72, merge commit `d02e3d6`) |
| 6 | Ưu tiên 2: "Cập nhật README hướng dẫn sử dụng ngắn gọn để người đánh giá dễ test nhanh" (#47, mục 3) | Nhóm Thai Tu Fashion (#47) | ✅ Đã thực hiện | Thêm mục "Test nhanh" vào README |
| 7 | "web đứng im mà không nói gì" khi máy chủ phản hồi chậm; đề xuất báo "Đang đánh thức máy chủ, đợi xíu nhé…" sau khoảng 3 giây, giới hạn chờ khoảng 60 giây kèm nút Thử lại, không khóa nút Exit (#71, góp ý 1, mức "lỗi nặng") | Nhóm FocusFlow (#71) | ⏸ Hoãn (chưa thực hiện thêm) | Đã có sẵn từ góp ý #47: Gameplay hiện thông báo đang tải khi bấm START TURN, chọn Fate và đổi câu hỏi; sau 6 giây giải thích rằng máy chủ có thể đang thức dậy (PR #69, merge commit `2c25d61`, dòng 3). Chưa làm thêm cho góp ý này: thông báo ở trang chủ (dòng "Checking…"), giới hạn chờ kèm nút Thử lại, mở khóa nút Exit khi đang chờ (PR #69 không đổi phần khóa nút), ngưỡng 3 giây (hiện là 6 giây). Nhóm chưa có thời gian trước hạn nộp 29/11/2026; sẽ nghiên cứu và sửa trong tương lai |
| 8 | "Màn điện thoại xoay ngang hơi chật": câu hỏi bị cắt, phải cuộn mới thấy nút Complete vì 4 thẻ trang trí hai bên; đề xuất ẩn thẻ trang trí khi màn hình thấp (#71, góp ý 2) | Nhóm FocusFlow (#71) | ⏸ Hoãn (chưa thực hiện) | Cùng nhóm việc bố cục màn nhỏ với dòng 4. Chưa kịp sửa và kiểm tra lại ở nhiều kích thước màn hình trước hạn nộp 29/11/2026. Việc cần làm sau: ẩn thẻ trang trí ở màn hình thấp (landscape), kiểm tra nút Complete không bị đẩy xuống |
| 9 | [Lỗi nhỏ] ngôi sao lấp lánh nằm trên chữ câu hỏi (ví dụ chữ "moment"); trên điện thoại nhãn "THE HOT SEAT" dính sát dòng đầu của câu hỏi (#71, góp ý 3) | Nhóm FocusFlow (#71) | ⏸ Hoãn (chưa thực hiện) | Chưa kịp sửa trước hạn nộp. Việc cần làm sau: đưa ngôi sao ra sau chữ hoặc làm mờ khi đang hiện câu hỏi, chừa thêm khoảng cách giữa nhãn hoạt động và câu hỏi |
| 10 | [Lỗi nhỏ] trên điện thoại, nút Exit đè lên nhãn chủ đề "Friends" ở màn "Ready to Connect?" (#71, góp ý 4) | Nhóm FocusFlow (#71) | ⏸ Hoãn (chưa thực hiện) | Cùng nhóm việc bố cục màn nhỏ với dòng 4. Việc cần làm sau: xếp nút Exit và nhãn chủ đề cạnh nhau có khoảng cách; nếu thiếu chỗ thì cho nhãn xuống dòng hoặc rút gọn |
| 11 | [Lỗi nhỏ] khi vòng quay đang chọn hoạt động, nút Exit bị khóa vẫn đè lên nhãn "Friends", hai chữ chồng thành "ExFriends" (#71, góp ý 5) | Nhóm FocusFlow (#71) | ⏸ Hoãn (chưa thực hiện) | Cùng nguyên nhân với dòng 10, sẽ sửa một lần cho mọi trạng thái kể cả khi nút bị khóa |
| 12 | Thanh cuộn trong hộp How to Play là thanh trắng mặc định, lệch tông với nền tím tối (#71, góp ý 6) | Nhóm FocusFlow (#71) | ⏸ Hoãn (chưa thực hiện) | Chưa kịp sửa trước hạn nộp. Việc cần làm sau: đổi màu thanh cuộn sang tím tối cho hợp nền |
| 13 | Khi mất mạng, dòng báo lỗi "The game service could not be reached…" nhỏ và nằm sát đáy, xa nút vừa bấm (#71, góp ý 7) | Nhóm FocusFlow (#71) | ⏸ Hoãn (chưa thực hiện) | Thông báo lỗi đã hiện đúng (M3 kiểm tra ở PR #69, đồng thời nhận xét dòng trạng thái ở đáy nhỏ và nhạt) nhưng vị trí và cỡ chữ chưa đổi. Việc cần làm sau: đưa thông báo lên ngay dưới nút vừa bấm, chữ to hơn, màu nổi |
| 14 | Trang kết thúc chỉ có "Great Conversations!"; đề xuất thêm một dòng tóm tắt kiểu "Friends · 10 lượt hoàn thành · 3 lượt bỏ qua", không cần chấm điểm (#71, góp ý 8) | Nhóm FocusFlow (#71) | ⏸ Hoãn (chưa thực hiện) | Không mâu thuẫn PRD: chỉ hiển thị số lượt hoàn thành và bỏ qua như thanh tiến độ trong ván, không chấm điểm. Wireframe có 2 thẻ tổng kết nhưng bản thật bỏ vì chế độ Unlimited không có số lượt cố định và chỉ tính hoạt động đã hoàn thành (README 2(a)). Việc cần làm sau: thêm một dòng tóm tắt ở Game Complete (cần kiểm tra dữ liệu phiên có sẵn ở trang này) |
| 15 | Nhãn "STEP 1 OF 2" khó hiểu vì hai bước đã nằm chung một khung; đề xuất bỏ nhãn hoặc đánh số "1" và "2" cạnh hai tiêu đề (#71, góp ý 9) | Nhóm FocusFlow (#71) | ⏸ Hoãn (chưa thực hiện) | Nhãn này được giữ từ wireframe (README 2(a)). Chưa kịp sửa trước hạn nộp. Việc cần làm sau: bỏ nhãn hoặc đánh số cạnh "Choose your conversation" và "Choose your session length" |

**Góp ý từ nhóm khác:** ngày 26/11/2026 nhóm đã nhờ FocuSpace (trong FocuSpace#164) và Thai Tu Fashion (trong thai_tu_fashion#51) review Let's Talk. Nhóm Thai Tu Fashion đã phản hồi bằng issue [#47](https://github.com/nguyenbaphat59-del/Let-s-Talk-project/issues/47) ngày 26/11/2026 (khoảng 21:30). FocuSpace chưa phản hồi tính đến 09:55 ngày 27/11/2026.

Nhóm FocusFlow (Trần Công Sanh, tài khoản `sanh2k6-sec`) đã gửi góp ý trong issue [#71](https://github.com/nguyenbaphat59-del/Let-s-Talk-project/issues/71) lúc 12:50 ngày 27/11/2026 (bài ghi ngày review là 26/11/2026). Nguyên văn nằm ở phần "Nguyên văn góp ý: issue #71" bên dưới; quyết định cho 9 góp ý nằm ở dòng 7–15 của bảng trên.

### Nguyên văn góp ý: issue #47

Tiêu đề: `[UI/UX & Demo Review] Nhận xét từ Nguyễn Trần Minh Nguyên (nhóm ThaiTuFashion)`. Tác giả: `nguyen06-vn`. Quyết định và PR tương ứng nằm ở các dòng 3–6 của bảng trên.

```text
Chào nhóm Let-s-Talk-project

Mình là Nguyễn Trần Minh Nguyên (nhóm ThaiTuFashion), sau khi xem repository và chạy thử bản deploy trên Vercel (`https://let-s-talk-project-frontend.vercel.app`), xin gửi đến nhóm một số nhận xét:

 1. Điểm mạnh
-Ý tưởng và ngữ cảnh rõ ràng:Web party game trực tuyến cho bạn bè và gia đình dễ hiểu, đúng mục đích sử dụng.
- Tổ chức repository & quy trình làm việc bài bản: Có tách rõ các thư mục (backend,database, docs, frontend, tools,github), có env.example, tài liệu thiết kế/wireframes trong docs, lịch sử commit/branch và PR rõ ràng.
- Thêm 1 ý thực tế khi test web, ví dụ: Giao diện trang chủ trực quan, các nút điều hướng chính dễ nhận diện.

2. Điểm cần cải thiện
- Điền lỗi UI/UX hoặc trải nghiệm thực tế bạn gặp khi bấm thử, ví dụ: Một số khu vực trên màn hình nhỏ còn hơi chật ,chuyển trạng thái giữa các lượt chơi chưa có phản hồi tải trang rõ ràng.
- Đối chiếu thêm giữa repo và bản chạy live, ví dụ: Một số nội dung tính năng ghi trong tài liệu hoặc commit chưa thấy hiển thị đầy đủ trên bản live.

 3. Đề xuất ưu tiên
- Ưu tiên 1: Sửa các lỗi ảnh hưởng trực tiếp tới luồng chơi chính hoặc bố cục trên thiết bị di động.
- Ưu tiên 2: Cập nhật README  hướng dẫn sử dụng ngắn gọn để người đánh giá dễ test nhanh toàn bộ luồng game.

Cảm ơn nhóm đã chia sẻ bài làm, chúc nhóm hoàn thiện bản demo thật mượt!
```

### Nguyên văn góp ý: issue #71

Tiêu đề: `Trần Công Sanh_FocusFlow đánh giá Nhóm 3-Lets Talk`. Tác giả: `sanh2k6-sec` (Trần Công Sanh, nhóm FocusFlow). Đăng lúc 12:50 ngày 27/11/2026 (giờ Việt Nam). Nhóm đánh số 9 góp ý theo thứ tự trong các mục "Đề xuất cải thiện": 1 máy chủ phản hồi chậm; 2 màn điện thoại xoay ngang; 3 ngôi sao và nhãn "THE HOT SEAT"; 4 nút Exit đè nhãn "Friends"; 5 "ExFriends" khi vòng quay chạy; 6 thanh cuộn hộp How to Play; 7 báo lỗi khi mất mạng; 8 tóm tắt ở trang kết thúc; 9 nhãn "STEP 1 OF 2". Quyết định và PR tương ứng nằm ở các dòng 7–15 của bảng trên. Ảnh minh hoạ (Hinh_01 đến Hinh_11) giữ nguyên đường dẫn GitHub. Một ký tự điều khiển form feed lẫn trong nguyên văn (sau chú thích Hình_02) đã được bỏ.

```text
Góp ý UI/UX cho Nhóm 3 (Let’s Talk)

Thông tin chung
- Nhóm được review: Nhóm 3 (Let’s Talk — party game trò chuyện)
- Cách review: dùng thử trực tiếp web đã triển khai
- Ngày review: 26/11/2026
- Người review: Trần Công Sanh
- Tóm tắt: 1 lỗi nặng, 3 lỗi nhỏ, còn lại là những chỗ nên chỉnh cho mượt hơn. Nhìn chung web đẹp, chơi trơn tru, lỗi nặng duy nhất chỉ xuất hiện trong tình huống cụ thể (máy chủ phản hồi chậm) và sửa được nhanh.
1. Usability (Tính khả dụng)

Điểm mạnh
- Luồng chơi rất gọn: chọn chủ đề, chọn số lượt, bấm Start là vào chơi, không cần đăng ký tài khoản.
- Đoạn intro có nút Skip intro, ai chơi lại lần hai không phải ngồi xem lại.
- Cả 4 hoạt động (Question Zone, Pick Your Fate, Random Event, Hot Seat) đều chạy đúng. Next Question đổi câu mà không tính lượt, Mystery bốc ngẫu nhiên đúng ý.
- Tải lại trang giữa ván vẫn giữ đúng câu đang chơi và đúng tiến độ, không bị mất ván.
- Mở thẳng trang chơi khi chưa có ván nào thì web tự đưa về trang chủ, không bị treo hay trắng trang.
- Chơi đủ 10 lượt thì tự chuyển sang trang kết thúc, bấm Play Again là vào ván mới ngay.

Đề xuất cải thiện
- [Lỗi nặng] Khi máy chủ phản hồi chậm (ví dụ lúc máy chủ miễn phí vừa “thức dậy” sau một lúc không ai dùng), web đứng im mà không nói gì. Ở trang chủ, dòng “Checking Friends · 10 activities…” nằm đó mãi và nút Start Playing cứ mờ. Trong ván, bấm Start Turn xong thì Start Turn, Exit và End Game đều bị khóa, chờ hơn 15 giây vẫn không có chữ nào, muốn thoát cũng không được, chỉ còn cách tải lại trang. Ai mở link đúng lúc máy chủ đang “ngủ” sẽ gặp đúng cảnh này.
  - Chờ quá khoảng 3 giây thì hiện câu kiểu “Đang đánh thức máy chủ, đợi xíu nhé…”. Đặt giới hạn thời gian chờ (khoảng 60 giây), quá thì báo lỗi kèm nút Thử lại. Nút Exit không nên bị khóa lúc đang chờ.

<img width="2340" height="1640" alt="Hinh_01" src="https://github.com/user-attachments/assets/fc25a459-62f2-4af2-ab23-4ed871e60b57" />

Hình: Trang chủ khi máy chủ phản hồi chậm, dòng “Checking…” đứng yên và nút Start Playing mờ mãi.

<img width="2524" height="1152" alt="Hinh_02" src="https://github.com/user-attachments/assets/faced717-c5a9-44b7-bf7e-f43cf61f521d" />

Hình: Sau khi bấm Start Turn, cả Start Turn, Exit và End Game đều bị khóa, không có dòng thông báo nào.
- Màn điện thoại xoay ngang hơi chật. Trong ván, câu hỏi bị cắt ngang màn hình và phải cuộn mới thấy nút Complete, vì 4 thẻ trang trí hai bên chiếm mất chỗ.
  - Khi màn hình thấp thì ẩn các thẻ trang trí, để câu hỏi và nút bấm lên trước.

<img width="2532" height="1170" alt="Hinh_03" src="https://github.com/user-attachments/assets/c75cd349-a89a-4aa9-9fba-eff4399fe267" />

Hình: Trong ván, thẻ trang trí chiếm chỗ hai bên, câu hỏi bị cắt ngang ở mép dưới.
2. Aesthetics (Tính thẩm mỹ)
Điểm mạnh
- Tông tím đậm kết hợp hiệu ứng kính mờ được giữ đều ở cả 5 trang, nhìn rất “ra chất game”.
- Mascot mèo đeo tai nghe dễ thương, dễ nhớ, xuất hiện đúng chỗ (trang chủ, logo, trang kết thúc).
- Intro “DROP YOUR PHONE. LET’S PLAY.” và vòng quay chọn hoạt động tạo cảm giác hồi hộp, hợp với không khí tiệc.
- Các hộp thoại Exit, End Game, How to Play cùng một kiểu, câu chữ ngắn gọn, nút chính và nút phụ phân biệt rõ.
Chủ đề và số lượt đang chọn có viền sáng và dấu tích, nhìn là biết mình đang chọn gì.

Đề xuất cải thiện
- [Lỗi nhỏ] Một số chi tiết trang trí đè lên chữ câu hỏi. Ngôi sao lấp lánh ở giữa màn chơi nằm ngay trên chữ (ví dụ trên chữ “moment”), che mất một phần chữ. Trên điện thoại, nhãn “THE HOT SEAT” dính sát vào dòng đầu của câu hỏi.
  - Đưa ngôi sao ra phía sau chữ hoặc làm mờ hẳn khi đang hiện câu hỏi. Chừa thêm khoảng cách giữa nhãn “THE HOT SEAT” và câu hỏi.

<img width="2240" height="920" alt="Hinh_04" src="https://github.com/user-attachments/assets/d30af6b4-778e-4200-ab86-a3f2da67d53c" />

Hình: Ngôi sao ở giữa màn chơi nằm đè lên chữ “moment” (laptop).

<img width="1560" height="640" alt="Hinh_05" src="https://github.com/user-attachments/assets/ba11682e-0152-4d7f-8613-806c82287f8e" />

Hình: Trên điện thoại, nhãn “THE HOT SEAT” dính sát dòng đầu của câu hỏi.
- [Lỗi nhỏ] Trên điện thoại, thanh trên cùng trong ván bị chen chúc: nút Exit nằm đè lên nhãn chủ đề “Friends”, chỉ còn thấy đuôi chữ “nds” thò ra sau nút. Người chơi không đọc được mình đang chơi chủ đề nào.
 - Xếp nút Exit và nhãn chủ đề cạnh nhau, có khoảng cách. Nếu không đủ chỗ thì cho nhãn chủ đề xuống dòng dưới hoặc rút gọn lại.

<img width="2160" height="1800" alt="Hinh_06" src="https://github.com/user-attachments/assets/3e8f06bb-e6e9-4282-94e3-1cd668c014f9" />

Hình: Trên điện thoại, ở màn “Ready to Connect?”, nút Exit đè lên nhãn “Friends” (khung đỏ).
- [Lỗi nhỏ] Lỗi chồng chữ này còn rối hơn khi vòng quay đang chọn hoạt động: nút Exit đang bị khóa (mờ đi) nhưng vẫn nằm đè lên nhãn “Friends”, hai chữ in chồng lên nhau thành “ExFriends”, không đọc được cả hai.
 -Sửa cùng cách với lỗi trên: tách nút Exit và nhãn chủ đề ra, để chữ không chồng lên nhau ở bất kỳ trạng thái nào, kể cả khi nút bị khóa.

<img width="2160" height="1800" alt="Hinh_07" src="https://github.com/user-attachments/assets/008c8e7c-e048-46ff-98b8-2fdcad3a3529" />

Hình: Trên điện thoại, ở màn “The Universe is choosing…”, chữ “Exit” và “Friends” chồng lên nhau (khung đỏ).
- Thanh cuộn trong hộp How to Play vẫn là thanh trắng mặc định của trình duyệt, nổi hẳn lên trên nền tím tối.
 - Đổi màu thanh cuộn sang tím tối cho hợp nền.

<img width="2715" height="1605" alt="Hinh_08" src="https://github.com/user-attachments/assets/92869440-f98c-4348-aeb3-5e64174d1bf7" />

Hình: Hộp How to Play, thanh cuộn trắng bên phải lệch tông với nền tối.
3. User-friendliness (Tính thân thiện với người dùng)
Điểm mạnh
- Mỗi bước đều có một dòng chữ nhỏ cho biết đang làm gì (“Ready to play…”, “Activity skipped. Pass the device to the next person.”), người mới chơi không bị lạc.
- Hộp thoại Exit và End Game nói rõ hậu quả trước khi bấm (ván sẽ bị xóa, lượt đang chơi không được tính), tránh bấm nhầm.
- Dùng bàn phím rất ổn: bấm Tab thì có viền sáng hiện rõ ở nút đang chọn, Esc đóng được hộp thoại, khi hộp thoại đang mở thì Tab chỉ chạy quanh các nút trong hộp.
- Có thể mở How to Play ngay giữa ván mà không mất lượt đang chơi.
- Khi mất mạng hẳn, web báo lỗi bằng câu dễ hiểu, không hiện mã lỗi khó hiểu. Suốt quá trình chơi thử không gặp lỗi hay trang trắng nào.

Đề xuất cải thiện
- Khi mất mạng, dòng báo lỗi “The game service could not be reached…” rất nhỏ và nằm sát đáy màn hình, cách xa nút Start Turn vừa bấm. Trên laptop màn thấp, dòng này còn nằm dưới mép màn hình, phải cuộn xuống mới thấy. Cả nhóm đang nhìn vào giữa màn nên rất dễ không ai thấy.
 - Đưa thông báo lên ngay dưới nút vừa bấm, chữ to hơn và có màu nổi (vàng hoặc hồng).

<img width="2634" height="1500" alt="Hinh_09" src="https://github.com/user-attachments/assets/31d1cab7-1444-4221-86ac-dcc5ebcddcc1" />

Hình: Khi mất mạng, dòng báo lỗi nhỏ nằm sát đáy, cách xa nút Start Turn vừa bấm.
- Trang kết thúc chỉ có lời chúc chung “Great Conversations!”, không cho biết ván vừa rồi chơi chủ đề gì, hoàn thành bao nhiêu lượt, bỏ qua bao nhiêu lượt. Chơi xong ai cũng muốn xem lại một chút.
 - Thêm một dòng tóm tắt kiểu “Friends · 10 lượt hoàn thành · 3 lượt bỏ qua”. Không cần chấm điểm, đúng tinh thần của app.

<img width="2592" height="1230" alt="Hinh_10" src="https://github.com/user-attachments/assets/47fd225c-dd52-4107-973a-7b3a4ff129a9" />

Hình: Trang kết thúc sau khi chơi đủ 10 lượt, chỉ có lời chúc chung.
- Nhãn “STEP 1 OF 2” ở góc khung chọn hơi khó hiểu: cả 2 bước (chọn chủ đề, chọn số lượt) đã nằm chung một khung, chọn xong bước 1 thì nhãn vẫn giữ nguyên, nên người dùng dễ nghĩ còn một trang nữa.
 - Bỏ nhãn này, hoặc đánh số “1” và “2” ngay cạnh hai tiêu đề “Choose your conversation” và “Choose your session length”.

<img width="2540" height="660" alt="Hinh_11" src="https://github.com/user-attachments/assets/379d1ffb-623b-45ec-8085-a1c4f5631759" />

Hình: Nhãn “STEP 1 OF 2” ở góc khung chọn, trong khi cả hai bước đã nằm chung một khung.
- - -
Nhìn chung, web của nhóm đã làm rất tốt. Luồng chơi gọn, giao diện tím đậm kết hợp mascot mèo có bản sắc riêng, bốn hoạt động chạy đúng, và các tình huống như tải lại trang hay mở thẳng trang chơi đều được xử lý ổn. Những lỗi mình nêu ở trên chủ yếu là chi tiết hoàn thiện, không ảnh hưởng đến việc chơi được cả ván. Mình hiểu các lỗi này không dễ sửa gọn trong thời gian ngắn, vì có chỗ phải đụng đến cách web chờ máy chủ và bố cục trên màn hình nhỏ, sửa vội dễ làm phát sinh lỗi mới. Vì vậy mình nghĩ nhóm không cần cố sửa hết. Nhóm có thể giữ nguyên bản hiện tại, vì sản phẩm đã đủ vững, và xem danh sách trên như hướng cải thiện cho các phiên bản sau.
```

### Quy tắc xử lý góp ý đã thống nhất trong nhóm

- Góp ý cải thiện khả năng sử dụng hoặc tiếp cận mà không đổi luật chơi đã duyệt thì được thực hiện trước.
- Góp ý mâu thuẫn với PRD (ví dụ thêm tài khoản, điểm số hoặc chơi trực tuyến nhiều người, những thứ PRD §1.3 đã loại trừ) thì không thực hiện, và lý do được ghi ở bảng trên.
- Mỗi mục được thực hiện có issue, nhánh riêng (ví dụ `fix/47-gameplay-loading`) và PR tham chiếu tới issue.