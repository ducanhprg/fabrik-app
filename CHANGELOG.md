<!-- One change per bullet, on one line: English, then the Vietnamese on the next line. The release workflow sends a version's section to Discord as it is. -->
# What's new in Fabrik · Có gì mới

Test builds (`-beta`) reach only a Fabrik set to get test versions; the same changes then come out for everyone.  
Bản thử (`-beta`) chỉ đến Fabrik đã bật nhận bản thử; sau đó các thay đổi này ra bản chính thức cho mọi người.

## 1.5.15

- Splitter: Grooves in Cut: click an ear, an arm or a hat and it comes off along the groove round it, or All parts finds and cuts every part at once.
  Splitter: Rãnh trong Cắt: nhấp vào tai, tay hay mũ và nó tách ra theo rãnh quanh nó, hoặc Mọi phần tìm và cắt mọi phần cùng lúc.
- Splitter: Patch: click an eye, a badge or a stripe and it comes off as a thin plate with a pocket that fits it.
  Splitter: Mảng: bấm vào con mắt, huy hiệu hay vạch sọc và nó tách ra thành miếng mỏng có hốc lắp vừa khít.
- Splitter: Closed outside line: no gap where the cut shows, the room the parts need is kept inside.
  Splitter: Đường ngoài khép kín: không hở ở chỗ thấy đường cắt, khoảng hở cần thiết nằm bên trong.
- Splitter: change a joint after the cut (pin, shape, size, clearance, side) without cutting again; left and right twins get the same pin.
  Splitter: đổi mối nối sau khi cắt (chốt, hình dạng, cỡ, khe hở, bên) mà không phải cắt lại; hai phần trái và phải giống nhau có cùng cỡ chốt.
- Splitter: Check parts shows how the parts join, the order to assemble them, and what will not come apart or may break; parts can also spread in that order.
  Splitter: Kiểm tra các phần cho thấy các phần nối thế nào, thứ tự ghép, và chỗ nào không tháo được hay dễ gãy; các phần cũng tách ra theo thứ tự đó.
- Splitter: Colours in Print: fewer colours on a painted model so it fits your filament slots, and smooth lines between colours.
  Splitter: Màu trong In: bớt màu cho mô hình đã tô để vừa số khe nhựa, và làm mượt đường ranh giữa các màu.
- Splitter: fixed: a 3MF opened right after the start was refused, and a plug could get a side pin that locked it in its hole.
  Splitter: đã sửa: file 3MF mở ngay sau khi khởi động bị từ chối, và nút cắt ra có thể bị chốt ngang khóa trong lỗ.
- Spotter: follows a printer that moves to a new network address, and says when another printer answers at the old one.
  Spotter: tự theo máy in khi nó đổi địa chỉ mạng, và báo khi một máy in khác trả lời ở địa chỉ cũ.
- Spotter: the print-started alert warns when filament tangle detection is off on a Snapmaker U1.
  Spotter: thông báo bắt đầu in cảnh báo khi phát hiện rối nhựa đang tắt trên Snapmaker U1.

## 1.5.14

- Splitter: one Cut tool in place of the old cut tools: Straight, Curved and Polygon lines drawn on the model, or Colour to cut along a painted colour's edge; Cut now or Draft, keep the original, spread the parts.
  Splitter: một công cụ Cắt thay cho các công cụ cắt cũ: vẽ đường Thẳng, Cong hay Đa giác lên mô hình, hoặc Màu để cắt theo mép vùng màu đã tô; Cắt ngay hoặc Nháp, giữ bản gốc, tách giãn các phần.
- Splitter: pins and sockets across every cut, sized from the cut face: tapered, cylinder, bullet or key.
  Splitter: chốt và lỗ khớp trên mọi vết cắt, cỡ theo mặt cắt: côn, trụ, đầu đạn hoặc khóa.
- Splitter: Line, Loop, Grid, By colour, Fit the bed, Auto regions and the other old cut tools are gone; the new Cut tool does their work.
  Splitter: Đường, Vòng, Lưới, Theo màu, Vừa bàn in, Vùng tự động và các công cụ cắt cũ khác đã bỏ; công cụ Cắt mới làm thay việc của chúng.
- Splitter: exported parts land on the slicer's bed instead of half off it, and a part cut by colour goes out in that one colour.
  Splitter: các phần xuất ra nằm gọn trên bàn in của slicer thay vì lòi ra ngoài một nửa, và phần cắt theo màu được xuất với đúng một màu đó.
- Splitter: a short first-use walkthrough of Cut, and Ctrl+Z undoes a colour cut.
  Splitter: hướng dẫn ngắn khi dùng Cắt lần đầu, và Ctrl+Z hoàn tác vết cắt theo màu.
- Spotter: with a local AI model (Ollama) on the PC, a failure alert says in one line what its photo shows.
  Spotter: nếu máy tính có mô hình AI cục bộ (Ollama), mỗi cảnh báo lỗi kèm một dòng mô tả ảnh chụp.
- Spotter: Settings > Alert history keeps the last 60 alerts with their photo; mark each a real failure or a false alarm, and the AI line learns from your answers.
  Spotter: Cài đặt > Lịch sử cảnh báo giữ 60 cảnh báo gần nhất kèm ảnh; đánh dấu từng cái là lỗi thật hay báo nhầm, và dòng AI học theo câu trả lời của bạn.

## 1.5.13

- New app, Colour Mixer: pick a colour and get an airbrush paint recipe from the paints you own, with a colour wheel, practice levels, a notebook and layered effects.
  Ứng dụng mới, Pha màu: chọn một màu và nhận công thức pha sơn airbrush từ chính các loại sơn bạn có, kèm bánh xe màu, các cấp luyện tập, sổ ghi chép và hiệu ứng nhiều lớp.
- Maker: a flexi hinge you can add to a model, and lamps: a lamp shade with a wave hole pattern and a lamp figure.
  Maker: bản lề dẻo gắn được vào mô hình, và đèn: chao đèn có hoa văn lỗ hình sóng cùng tượng đèn.
- Splitter: flat cuts are made directly instead of by the boolean engine, so a big model cuts in seconds, and every cut is checked for parts you can print; a cut never leaves an open part.
  Splitter: mặt cắt phẳng được tạo trực tiếp thay vì qua bộ tính khối, nên mô hình lớn cắt trong vài giây, và mỗi lần cắt đều được kiểm tra xem các phần có in được không; vết cắt không bao giờ để lại phần hở.
- Splitter: a Loop ring follows the line you drew, a push is checked as soon as you set its depth (with a safe depth to use), and a ring that does not part the model reaches across until it does.
  Splitter: vòng cắt Vòng đi đúng theo nét bạn vẽ, độ ấn được kiểm tra ngay khi đặt độ sâu (kèm độ sâu an toàn nên dùng), và vòng chưa tách được mô hình sẽ vươn ngang cho tới khi tách được.
- Splitter: the part that comes off shows live while you draw, rings round each leg free a figure from its base, Across wraps a ring round a limb, rings can be named and pins turned with R.
  Splitter: phần sẽ tách ra hiện trực tiếp khi bạn vẽ, các vòng quanh từng chân tách tượng khỏi đế, Ngang quấn một vòng quanh chi, vòng đặt tên được và chốt xoay được bằng R.
- Splitter: Dovetail joint for Line and straight cuts, Auto regions splits a figure along its grooves, and a Circle plug can end rounded so it slides into its socket.
  Splitter: mộng đuôi én cho Đường và các vết cắt thẳng, Vùng tự động tách tượng theo các rãnh của nó, và nút bịt Hình tròn có thể bo tròn đầu để trượt vào lỗ.
- Splitter: Repair never changes the shape, the status bar shows the size of what is selected with the printer's build volume, and a crashed cutting engine restarts by itself.
  Splitter: Sửa lỗi không bao giờ làm đổi hình dạng, thanh trạng thái hiện kích thước vật đang chọn cùng khung in của máy, và bộ cắt bị treo sẽ tự khởi động lại.
- Spotter: printer errors reach Telegram in plain words, and stopping, pausing or resuming a U1 no longer reports a false failure.
  Spotter: lỗi của máy in gửi lên Telegram bằng lời dễ hiểu, và dừng, tạm dừng hay tiếp tục U1 không còn báo lỗi nhầm.

## 1.5.12

- Splitter: By colour is one card: click the colours you want, preview, then Split; the borders stay exactly as painted, and the cut faces come out smooth and take their own part's colour.
  Splitter: Theo màu giờ là một thẻ: bấm chọn màu, xem trước rồi Tách; đường viền giữ đúng như đã tô, và mặt cắt ra mịn, mang màu của chính phần đó.
- Splitter: By colour places pins like the other cut tools: Show pins, then drag a pin, or press M to move it and S to size it; each pin is drawn as the shape that will be cut, and Undo steps through the pins before it touches the model.
  Splitter: Theo màu đặt chốt như các công cụ cắt khác: Xem chốt, rồi kéo chốt, hoặc bấm M để dời và S để đổi cỡ; mỗi chốt được vẽ đúng hình sẽ cắt, và Hoàn tác lùi qua các chốt trước khi đụng tới mô hình.
- Splitter: Loop cuts along the model's own surface, much faster (half a second where it took up to a minute), and a Circle can be pushed in as a plug.
  Splitter: Vòng cắt theo chính bề mặt mô hình, nhanh hơn nhiều (nửa giây ở chỗ trước mất tới một phút), và một Hình tròn có thể ấn vào thành nút bịt.
- Splitter: a small plug (an eye in a ball) is cut instead of refused.
  Splitter: nút bịt nhỏ (con mắt trên quả bóng) giờ được cắt thay vì bị từ chối.
- Splitter: Add pins has Holes: a hole for a magnet, a steel pin or a rod, with the matching hole in the part it touches.
  Splitter: Thêm chốt có Lỗ: lỗ cho nam châm, chốt thép hay thanh, kèm lỗ khớp ở phần tiếp giáp.
- Splitter: Paint > Shape can cut out, make a flat pocket, or keep only the shape.
  Splitter: Tô vùng > Hình dạng có thể khoét thủng, tạo hốc đáy phẳng, hoặc chỉ giữ lại phần hình.
- Splitter: an imported file's objects move together as one group, and the group takes the file's name.
  Splitter: các vật trong một tệp nhập vào di chuyển cùng nhau thành một nhóm, và nhóm mang tên của tệp.
- Splitter: painting no longer lags on big models, and Repair closes models it used to leave with bad edges.
  Splitter: tô màu không còn giật trên mô hình lớn, và Sửa lỗi giờ khép kín được những mô hình trước đây còn sót cạnh lỗi.

## 1.5.11

- Splitter: Loop and Line now cut together, so a ring and a surface can part a model that neither parts alone, and one Cuts list manages them, tagged by tool.
  Splitter: Vòng và Đường giờ cắt cùng lúc, nên một vòng và một mặt có thể tách mẫu mà riêng từng cái không tách được, và một danh sách Vết cắt quản lý tất cả, có ghi công cụ.
- Splitter: what you draw in one cut tool stays in view when you change tools; click it to go back to it.
  Splitter: nét vẽ ở một công cụ cắt vẫn hiện khi đổi công cụ; bấm vào để quay lại.
- Splitter: parts move as in a slicer: drag one, or press M or R. Object and Transform are gone; Drop, Centre and Reset are in the Objects Manager, and a moved part has Put it back when a cut needs it.
  Splitter: di chuyển phần như trong slicer: kéo, hoặc bấm M hay R. Không còn Vật và Biến đổi; Hạ xuống, Giữa và Đặt lại nằm trong Quản lý vật, và phần đã dời có nút Đặt lại chỗ cũ khi cần cắt.
- Splitter: red marks on a refused cut can be clicked and deleted one by one, or all at once, and Undo clears them.
  Splitter: dấu đỏ của vết cắt bị từ chối có thể bấm chọn và xoá từng dấu hoặc xoá tất cả, và Hoàn tác sẽ xoá chúng.
- Maker, Splitter and Bracer: a new Help card and switch, and green marks on what to press next.
  Maker, Splitter và Bracer: thẻ và công tắc Hỗ trợ mới, cùng dấu xanh lá ở nút cần bấm tiếp theo.

## 1.5.10

- Splitter: a refused Loop now shows clean red rings on what still holds the model, one for each place, and one press adds them to the cut.
  Splitter: vòng cắt bị từ chối giờ hiện các vòng đỏ gọn gàng ở nơi mẫu còn dính, mỗi chỗ một vòng, và một lần bấm sẽ thêm chúng vào vết cắt.
- Splitter: a model opens straight in the Cut tools, without the question panel, and Cut sits above Auto split.
  Splitter: mô hình mở thẳng vào công cụ Cắt, không còn bảng hỏi, và Cắt nằm trên Tự chia.
- Splitter: a reduced model keeps its name.
  Splitter: mô hình đã giảm vẫn giữ nguyên tên.

## 1.5.9

- Report: the picture now shows only Fabrik's own window, never a notification or another app lying over it.
  Báo lỗi: ảnh chụp giờ chỉ có cửa sổ của Fabrik, không bao giờ có thông báo hay ứng dụng khác nằm đè lên.
- Spotter's windows and every question Fabrik asks now share one look, with the close button in the same corner, in day and night.
  Các cửa sổ của Spotter và mọi câu hỏi của Fabrik giờ dùng chung một giao diện, nút đóng ở cùng một góc, cả ban ngày lẫn ban đêm.
- Splitter, Loop: the smoothing tools stay on every ring and its face, and Flatten is always there on a ring.
  Splitter, Vòng: các công cụ làm mượt luôn có trên mọi vòng và mặt của nó, và nút Làm phẳng luôn có trên vòng.
- Splitter, Line: an un-closed section can be deleted by itself, keeping the rest of the cut.
  Splitter, Đường: có thể xoá riêng một đoạn chưa khép kín mà vẫn giữ phần còn lại của vết cắt.

## 1.5.8

- Splitter: a Loop that does not cut now says what is wrong and marks where on the model, instead of a general message.
  Splitter: vòng cắt không cắt được giờ cho biết lỗi cụ thể và đánh dấu vị trí trên mô hình, thay vì thông báo chung chung.
- Splitter: the search for where a cut is still joined now finishes on big models.
  Splitter: việc tìm chỗ vết cắt còn dính giờ hoàn tất được trên mô hình lớn.
- The update window and the report window now follow Fabrik's look, in day and night, on every page.
  Cửa sổ cập nhật và cửa sổ báo lỗi giờ theo giao diện của Fabrik, cả ban ngày lẫn ban đêm, trên mọi trang.

## 1.5.7

- Splitter: delete the selected parts with Delete or Ctrl D, and use Ctrl C, Ctrl X and Ctrl V on them. A pasted part lands beside the original, and Ctrl Z undoes any of these.
  Splitter: xoá các phần đã chọn bằng Delete hoặc Ctrl D, và dùng Ctrl C, Ctrl X, Ctrl V với chúng. Phần được dán sẽ nằm cạnh bản gốc, và Ctrl Z hoàn tác được mọi thao tác này.

## 1.5.6

- Splitter: big 3MF projects now open, even ones too large to load before, and much faster and with less memory.
  Splitter: các dự án 3MF lớn giờ mở được, kể cả những tệp trước đây quá lớn không tải nổi, nhanh hơn nhiều và tốn ít bộ nhớ hơn.
- Splitter: slicer-only parts such as modifiers are left out of a 3MF import, and a project with very many parts keeps each object as its own part.
  Splitter: các phần chỉ dùng trong slicer như phần điều chỉnh được bỏ qua khi nhập 3MF, và dự án có rất nhiều phần vẫn giữ mỗi vật là một phần riêng.
- Splitter: a sliced print file or a damaged 3MF now says what is wrong and what to do.
  Splitter: tệp in đã cắt lớp hoặc tệp 3MF bị hỏng giờ cho biết vấn đề và cách xử lý.
- Splitter: the check before cutting is faster and no longer stops on very large models.
  Splitter: bước kiểm tra trước khi cắt nhanh hơn và không còn dừng lại với mô hình rất lớn.
- Bracer and Maker: mirrored parts in a 3MF keep their outside out.
  Bracer và Maker: các phần được lật gương trong 3MF giữ đúng mặt ngoài.
- Splitter: each import writes how it went to the log, without the model, so a failed file can be fixed even if you cannot send it.
  Splitter: mỗi lần nhập đều ghi kết quả vào nhật ký, không kèm mô hình, để vẫn sửa được lỗi dù bạn không thể gửi tệp.

## 1.5.5

- The Fabrik label in the top bar now opens a menu: Check for update, and About.
  Nhãn Fabrik trên thanh trên cùng giờ mở một menu: Kiểm tra cập nhật và Giới thiệu.
- Spotter on a phone or another computer looks right again: its buttons and fields had lost their style.
  Spotter trên điện thoại hoặc máy khác đã hiển thị đúng trở lại: các nút và ô nhập từng bị mất định dạng.

## 1.5.4

- Fabrik now keeps a log file a day for each tool, in the data\logs folder next to fabrik.exe, and clears old ones by itself. If the report flag ever fails, send us that folder.
  Fabrik giờ giữ mỗi công cụ một tệp nhật ký mỗi ngày, trong thư mục data\logs cạnh fabrik.exe, và tự xoá tệp cũ. Nếu cờ báo lỗi không hoạt động, hãy gửi thư mục đó cho chúng tôi.
- Reports now include those logs and counts of which panels, buttons and keys are used, collected only to improve Fabrik and not to collect personal information. They stay on your computer unless you send a report; About Fabrik explains what is kept.
  Báo lỗi giờ kèm các nhật ký đó và số đếm bảng, nút, phím được dùng, chỉ để cải thiện Fabrik, không nhằm thu thập thông tin cá nhân. Chúng nằm trên máy bạn trừ khi bạn gửi báo lỗi; mục Giới thiệu Fabrik có giải thích những gì được giữ.

## 1.5.3

- Spotter now has the same look and controls as the other apps, in day and night.
  Spotter giờ có cùng giao diện và nút điều khiển với các ứng dụng khác, cả ban ngày lẫn ban đêm.
- Splitter: Transform and the Objects Manager start folded, so the 3D view has more room. Press a header to open one and it stays open. Notifications stays open.
  Splitter: Biến đổi và Quản lý vật mặc định được thu gọn để khung 3D rộng hơn. Bấm tiêu đề để mở và nó sẽ giữ nguyên. Thông báo vẫn luôn mở.
- Splitter: a folded Objects Manager now folds completely.
  Splitter: Quản lý vật khi thu gọn giờ thu gọn hoàn toàn.
- Splitter: day mode no longer has leftover night colours in selections, scrollbars and buttons.
  Splitter: chế độ ban ngày không còn sót màu ban đêm ở vùng chọn, thanh cuộn và nút.
- The language screen at first launch now follows Fabrik's look and your day or night setting.
  Màn hình chọn ngôn ngữ lúc mở lần đầu giờ theo giao diện của Fabrik và chế độ ngày hoặc đêm của bạn.

## 1.5.2

- When a file does not load, the message now shows what went wrong. If buttons stop answering or cuts fail, press Copy details on the card and send it to us.
  Khi một tệp không tải được, thông báo giờ cho biết lỗi cụ thể. Nếu các nút không phản hồi hoặc không cắt được, hãy bấm Sao chép chi tiết trên thẻ và gửi cho chúng tôi.

## 1.5.1

- Fabrik: when an open window loses Fabrik behind it (two windows open and the first one closed), it now carries on by itself, and buttons that stopped answering work again.
  Fabrik: khi cửa sổ đang mở mất kết nối với Fabrik (mở hai cửa sổ rồi đóng cửa sổ đầu), giờ nó tự chạy tiếp, và các nút không còn phản hồi sẽ hoạt động lại.
- Splitter: if the cutting engine cannot load, the card says so instead of blaming the model, and Try again works without restarting Fabrik.
  Splitter: nếu không tải được bộ cắt, thông báo nói đúng lỗi thay vì đổ cho mẫu, và Thử lại hoạt động mà không cần mở lại Fabrik.
- The report flag says what is wrong when it cannot open, instead of doing nothing.
  Cờ báo lỗi cho biết vấn đề khi không mở được, thay vì không phản hồi.
- Splitter: the side panel opens and closes with its arrow, the tab beside the rail, or Alt+B, and stays as you left it.
  Splitter: bảng bên đóng mở bằng mũi tên, thẻ cạnh thanh công cụ hoặc Alt+B, và giữ nguyên như bạn để.
- Splitter: the Next tip is smaller, and × folds it to a small chip that stays folded. Press the chip to see it again.
  Splitter: gợi ý Tiếp theo nhỏ hơn, và nút × thu nó thành một nhãn nhỏ và giữ nguyên. Bấm nhãn để xem lại.
- Splitter: a refused cut no longer waits long to find where the model is still joined.
  Splitter: vết cắt bị từ chối không còn phải chờ lâu để tìm chỗ mẫu còn dính.
- Splitter, Line: what is left out of a cut no longer leaves a thin film joining the parts, and a cut that cannot part the model says why.
  Splitter, Đường: phần bỏ khỏi vết cắt không còn để lại lớp màng mỏng nối các phần, và vết cắt không tách được mẫu sẽ nói rõ lý do.
- Splitter: files opened together keep their places relative to each other.
  Splitter: các tệp mở cùng lúc giữ nguyên vị trí tương đối với nhau.
- Splitter, Hollow: the pins from a cut stay solid, and drain holes go round them.
  Splitter, Làm rỗng: chốt từ vết cắt vẫn đặc, và lỗ thoát đi vòng qua chúng.
- Splitter, Paint: Push in Loop turns the paint edge into rings. A push that runs out of the model says so.
  Splitter, Tô vùng: Đẩy trong Vòng biến viền tô thành các vòng. Phần đẩy chạy ra ngoài mẫu sẽ được báo rõ.
- Splitter: more text in Vietnamese, and the right panel no longer cuts off its last line.
  Splitter: thêm nhiều chữ tiếng Việt, và bảng bên phải không còn bị cắt mất dòng cuối.

## 1.5.0

- Splitter, Line: a new Line tool replaces Plane. Draw a line, or press X, Y, Z or View, for a surface you can bend through the model to follow a seam, with rows, columns, points and a green line showing where the cut will run.
  Splitter, Đường: công cụ Đường mới thay cho Mặt phẳng. Vẽ một đường, hoặc bấm X, Y, Z hay Xem, để có một mặt uốn được xuyên qua mẫu theo đường nối, với hàng, cột, điểm và đường xanh chỉ chỗ sẽ cắt.
- Splitter, Line: a cell is split by the green line. Click a section, Shift click to add more, and Delete removes only that section. Where the surface stops inside the model, the open line is left out of the cut.
  Splitter, Đường: đường xanh chia ô thành các phần. Bấm một phần, Shift bấm để chọn thêm, và Delete chỉ xoá phần đó. Chỗ mặt dừng bên trong mẫu thì đường hở không được tính vào vết cắt.
- Splitter, Loop: push a ring's face into the part to make a cup and plug. Draw more pushes on its floor, and tilt, move or resize the floor.
  Splitter, Vòng: đẩy mặt của vòng vào trong phần để tạo hốc và chốt cắm. Vẽ thêm phần đẩy trên đáy, và nghiêng, di chuyển hoặc đổi cỡ đáy.
- Splitter, Loop: Circle drags a ring out on the surface, and a planned pin can be moved on the cut face before cutting.
  Splitter, Vòng: Hình tròn kéo một vòng ra trên bề mặt, và có thể dời chốt dự kiến trên mặt cắt trước khi cắt.
- Splitter: new arrows and handles on parts and cut tools. M moves, E extrudes a face, R rotates, S scales. Scale corners resize evenly, and you can type exact numbers.
  Splitter: mũi tên và tay cầm mới trên các phần và công cụ cắt. M di chuyển, E đùn mặt, R xoay, S đổi tỉ lệ. Góc của Tỉ lệ đổi cỡ đều, và có thể gõ số chính xác.
- Splitter: each cut tool lists its own keys in its panel, and the guiding messages match today's tools.
  Splitter: mỗi công cụ cắt liệt kê phím của nó trong bảng, và các lời hướng dẫn khớp với công cụ hiện tại.
- Splitter, Mask: the brush paints from every cut tool, and Hide the rest works with them.
  Splitter, Mặt nạ: cọ tô được từ mọi công cụ cắt, và Ẩn phần còn lại dùng được cùng chúng.
- Splitter: closing Fabrik with unsaved work offers to save it first.
  Splitter: khi đóng Fabrik mà còn việc chưa lưu, Fabrik sẽ hỏi lưu trước.
- Splitter: the Curve tool is gone: Line and Loop do its job.
  Splitter: công cụ Đường cong đã bỏ: Đường và Vòng làm được việc của nó.

## 1.4.5

- Splitter: click a point, ring, drawn line, surface or curve and press Delete to remove it. Undo brings back everything except a curve.
  Splitter: bấm vào một điểm, vòng, đường đã vẽ, mặt cắt hoặc đường cong rồi nhấn Delete để xoá. Hoàn tác lấy lại được mọi thứ, trừ đường cong.
- Splitter, Plane: the line round the model shows points. Drag one to shape the cut by hand: the surface becomes rings in Loop. One Undo puts the surface back.
  Splitter, Mặt phẳng: đường quanh mẫu hiện các điểm. Kéo một điểm để tự chỉnh vết cắt: mặt cắt thành các vòng trong Vòng. Hoàn tác một lần để lấy lại mặt cắt.
- Splitter, Plane: click a surface in the view to select it, and choose a pin for each surface.
  Splitter, Mặt phẳng: bấm vào một mặt trong khung nhìn để chọn, và chọn chốt cho từng mặt.
- Splitter, Loop: Auto loop rings show their points, and drawn lines are listed so you can pick one.
  Splitter, Vòng: vòng tự động hiện các điểm, và các đường đã vẽ có trong danh sách để chọn.
- Splitter, Loop: Place points shows a clear line to the cursor and how the ring will close; on the first point it turns green.
  Splitter, Vòng: Đặt điểm hiện đường rõ tới con trỏ và cách vòng sẽ khép lại; tới điểm đầu tiên thì đường chuyển sang màu xanh.
- Splitter: Explode reaches the chosen distance on a compact model, and Spread the parts goes to 200 mm.
  Splitter: Tách rời đạt đúng khoảng cách đã chọn trên mẫu nhỏ gọn, và thanh Dãn các phần ra lên tới 200 mm.

## 1.4.4

- Splitter, Loop: a ring that follows a collar or a strap now cuts right through instead of being refused as "does not part the model".
  Splitter, Vòng: vòng chạy theo cổ áo hoặc dây áo giờ cắt đứt hẳn, không còn bị từ chối với thông báo "không tách được mẫu".

## 1.4.3

- Fabrik shows its version in the window title and the top bar, and a report carries it in its file name, so you can always tell which version you are on.
  Fabrik hiện số phiên bản trên thanh tiêu đề và thanh trên cùng, và báo lỗi ghi số phiên bản trong tên tệp, nên bạn luôn biết mình đang dùng bản nào.
- Splitter, Cut: a loading window covers the app as soon as you press Cut, so a big model no longer looks frozen.
  Splitter, Cắt: cửa sổ chờ phủ lên ứng dụng ngay khi bấm Cắt, nên mẫu lớn không còn trông như bị treo.
- Splitter, Cut: when a cut cannot part the model, the loading window says so at once, while it looks for where the model is still joined. Press Stop if you don't need the red line: nothing has been cut.
  Splitter, Cắt: khi vết cắt không tách được mẫu, cửa sổ chờ báo ngay, trong lúc tìm chỗ còn dính. Bấm Dừng nếu không cần xem đường đỏ: chưa có gì bị cắt.

## 1.4.2

- Splitter, Cut: pressing Cut on a big model no longer freezes the app. The check before the cut runs in the background, and Stop ends it.
  Splitter, Cắt: bấm Cắt với mẫu lớn không còn làm treo ứng dụng. Bước kiểm tra trước khi cắt chạy ngầm, và nút Dừng kết thúc được nó.
- Splitter: the loading card shows how far a cut is, as a percentage beside the seconds; work that cannot be measured shows the seconds.
  Splitter: thẻ chờ cho biết vết cắt đã xong bao nhiêu, bằng phần trăm cạnh số giây; việc không đo được thì hiện số giây.
- Splitter: Undo and Redo go back exactly one step in Loop, Plane, Shape and Curve, and bring back the tool you had selected. Deleting a plane and moving a slider are steps too.
  Splitter: Hoàn tác và Làm lại lùi đúng một bước trong Vòng, Mặt phẳng, Hình và Cắt cong, và trả lại công cụ bạn đang chọn. Xóa mặt phẳng và kéo thanh trượt cũng là một bước.
- Splitter, Loop: Preview split shows the parts apart, each ring has its own pin, and Undo takes back Carry on before the cut.
  Splitter, Vòng: Xem trước khi chia hiện các phần tách rời, mỗi vòng có chốt riêng, và Hoàn tác lấy lại Cắt tiếp trước khi lấy lại vết cắt.
- Splitter, Loop: click a ring or its button to edit it, in any order. Rings are numbered, the one being edited stands out, and the ring buttons hold their text in Vietnamese.
  Splitter, Vòng: bấm vào một vòng hoặc nút của nó để sửa, theo thứ tự nào cũng được. Các vòng được đánh số, vòng đang sửa nổi bật, và chữ tiếng Việt nằm gọn trong nút vòng.
- Splitter, Loop: Ctrl+drag shapes a ring at one spot, Ctrl+click adds one point, and Add points says what to do when a ring is full.
  Splitter, Vòng: Ctrl+kéo chỉnh vòng tại một chỗ, Ctrl+bấm thêm một điểm, và Thêm điểm cho biết phải làm gì khi vòng đã đầy.
- Splitter, Loop: when rings do not part the model, the red line shows where it is still joined, looked for away from the cut.
  Splitter, Vòng: khi các vòng không tách được mẫu, đường đỏ chỉ chỗ còn dính, được tìm ở xa vết cắt.
- Splitter, Base: Flatten base and Extend base work inside the app, with nothing else to start. A failed run leaves the part as it was, and a finished one is one Undo step.
  Splitter, Đế: Làm phẳng đế và Kéo dài đế chạy ngay trong ứng dụng, không cần khởi động gì thêm. Lần chạy lỗi giữ nguyên phần như cũ, lần chạy xong là một bước Hoàn tác.
- Splitter: Inspect & repair, Shapes & Boolean, Sculpt, Moulds and Paint image open from the Print rail.
  Splitter: Kiểm tra & sửa, Hình khối & Boolean, Điêu khắc, Khuôn và Tô ảnh mở từ thanh In.

## 1.4.1-beta.1 (test build · bản thử)

- Splitter, Base: Flatten base and Extend base now work inside the app, with nothing else to start. A failed run leaves the part as it was, and a finished one is one Undo step.
  Splitter, Đế: Làm phẳng đế và Kéo dài đế giờ chạy ngay trong ứng dụng, không cần khởi động gì thêm. Lần chạy lỗi giữ nguyên phần như cũ, lần chạy xong là một bước Hoàn tác.
- Splitter, By colour: a new Show colour cuts button draws where each colour edge would be cut, with thick outlined lines; edges that cannot be cut are drawn in red with the reason.
  Splitter, Theo màu: nút Hiện vết cắt theo màu mới vẽ chỗ mỗi biên màu sẽ bị cắt bằng nét dày có viền; biên không cắt được vẽ màu đỏ kèm lý do.
- Splitter, Colours: a new Snap colour edges to grooves button moves each colour edge you drew into the nearest groove or crease of the surface, so colours change where the model does.
  Splitter, Màu: nút Kéo biên màu vào rãnh mới đưa mỗi biên màu bạn vẽ vào rãnh hoặc nếp gần nhất của bề mặt, để màu đổi đúng chỗ mẫu đổi.
- Splitter, Draw: a loop that cannot part the model no longer leaves a spinner running that cannot be stopped; the warning stays in the notes with its Cut out as a patch button.
  Splitter, Vẽ: vòng cắt không tách được mẫu không còn để lại vòng xoay chạy mãi không dừng được; cảnh báo nằm trong thông báo cùng nút Cắt thành miếng vá.
- Splitter, Cut: a check after every cut says whether each part is a closed solid, whether the parts hold the volume of the model, and how close the parts come to each other (the cut gap), and warns when something is wrong. On a model of a million triangles it runs after the result is on screen.
  Splitter, Cắt: sau mỗi lần cắt có bước kiểm tra xem từng phần có kín không, tổng thể tích các phần có đủ không và các phần cách nhau bao nhiêu (khe cắt), và cảnh báo khi có gì không ổn. Với mẫu cả triệu tam giác, bước này chạy sau khi kết quả đã hiện.
- Splitter, Loop: a ring that leaves a thin lid, cap or brim (under about 0.6 mm) is no longer refused as "does not separate".
  Splitter, Vòng: vòng cắt để lại nắp, chóp hoặc vành mỏng (dưới khoảng 0,6 mm) không còn bị từ chối với thông báo "không tách được".
- Splitter: a cut that fails now says why in plain words and what to do: the cut misses the model, stops on it, stays inside it, runs too close to the surface, the gap takes all of one side, a loop has too few points or crosses itself.
  Splitter: vết cắt thất bại giờ nói rõ lý do và cách xử lý: vết cắt lệch khỏi mẫu, dừng trên mẫu, nằm trọn bên trong, đi quá sát bề mặt, khe cắt ăn hết một bên, vòng có quá ít điểm hoặc tự cắt qua chính nó.
- Splitter: when a cut leaves the model in one piece, a red line on the model shows the place that still holds it together.
  Splitter: khi vết cắt chưa tách được mẫu, một đường đỏ trên mẫu chỉ ra chỗ còn giữ hai bên dính lại.
- Splitter: a model made of separate closed pieces no longer gets a card saying it will not cut; one line says what is ready before you cut.
  Splitter: mẫu gồm nhiều mảnh kín rời nhau không còn bị báo là không cắt được; một dòng cho biết mẫu đã sẵn sàng trước khi cắt.
- Splitter, Export 3MF: every part is checked as the slicer will read it first; a wall too thin for the file's numbers is written with more digits, and a part that cannot be written is stopped with the reason.
  Splitter, Xuất 3MF: mỗi phần được kiểm tra trước theo cách slicer sẽ đọc; thành quá mỏng so với độ chính xác của tệp sẽ được ghi nhiều chữ số hơn, phần không ghi được sẽ bị dừng kèm lý do.
- Splitter: Hollow, Add peg, Grid, Base and Fit the bed work again on a model that needs a repair first (they stopped with a meaningless error); a failed Hollow or Auto Finish now really leaves everything as it was.
  Splitter: Làm rỗng, Thêm chốt, Lưới, Đế và Cho vừa bàn in lại chạy được với mẫu cần sửa trước (trước đây dừng với lỗi vô nghĩa); Làm rỗng hoặc Hoàn thiện tự động thất bại giờ thật sự giữ nguyên mọi thứ.
- Splitter: a loose fragment folded back into a part no longer touches the part beside it, which could weld the two together in the print.
  Splitter: mảnh rời được gộp lại vào một phần không còn chạm phần bên cạnh, điều có thể làm hai phần dính nhau khi in.
- Splitter: the check after a cut now runs after every kind of cut, knows a press fit from a fault, and says when pieces already overlapped before the cut.
  Splitter: bước kiểm tra sau khi cắt giờ chạy sau mọi kiểu cắt, phân biệt được khớp ép với lỗi, và cho biết khi các mảnh đã chồng lên nhau từ trước khi cắt.
- Reports: the report now says which part went wrong (the tool in use is chosen for you), takes pictures pasted with Ctrl+V, and carries Splitter's last messages and state; every Splitter error ends with a short code you can quote.
  Báo lỗi: báo lỗi giờ cho chọn chức năng bị lỗi (chọn sẵn công cụ đang dùng), nhận ảnh dán bằng Ctrl+V, và kèm các thông báo cùng trạng thái gần nhất của Splitter; mỗi lỗi của Splitter có một mã ngắn để bạn đọc cho mình.

## 1.4.1

- Splitter, By colour: a new Show colour cuts button draws where each colour edge would be cut, with thick outlined lines; edges that cannot be cut are drawn in red with the reason.
  Splitter, Theo màu: nút Hiện vết cắt theo màu mới vẽ chỗ mỗi biên màu sẽ bị cắt bằng nét dày có viền; biên không cắt được vẽ màu đỏ kèm lý do.
- Splitter, Colours: a new Snap colour edges to grooves button moves each colour edge you drew into the nearest groove or crease of the surface, so colours change where the model does.
  Splitter, Màu: nút Kéo biên màu vào rãnh mới đưa mỗi biên màu bạn vẽ vào rãnh hoặc nếp gần nhất của bề mặt, để màu đổi đúng chỗ mẫu đổi.
- Splitter, Draw: a loop that cannot part the model no longer leaves a spinner running that cannot be stopped; the warning stays in the notes with its Cut out as a patch button.
  Splitter, Vẽ: vòng cắt không tách được mẫu không còn để lại vòng xoay chạy mãi không dừng được; cảnh báo nằm trong thông báo cùng nút Cắt thành miếng vá.
- Splitter, Cut: a check after every cut says whether each part is a closed solid, whether the parts hold the volume of the model, and how close the parts come to each other (the cut gap), and warns when something is wrong. On a model of a million triangles it runs after the result is on screen.
  Splitter, Cắt: sau mỗi lần cắt có bước kiểm tra xem từng phần có kín không, tổng thể tích các phần có đủ không và các phần cách nhau bao nhiêu (khe cắt), và cảnh báo khi có gì không ổn. Với mẫu cả triệu tam giác, bước này chạy sau khi kết quả đã hiện.
- Splitter, Loop: a ring that leaves a thin lid, cap or brim (under about 0.6 mm) is no longer refused as "does not separate".
  Splitter, Vòng: vòng cắt để lại nắp, chóp hoặc vành mỏng (dưới khoảng 0,6 mm) không còn bị từ chối với thông báo "không tách được".
- Splitter: a cut that fails now says why in plain words and what to do: the cut misses the model, stops on it, stays inside it, runs too close to the surface, the gap takes all of one side, a loop has too few points or crosses itself.
  Splitter: vết cắt thất bại giờ nói rõ lý do và cách xử lý: vết cắt lệch khỏi mẫu, dừng trên mẫu, nằm trọn bên trong, đi quá sát bề mặt, khe cắt ăn hết một bên, vòng có quá ít điểm hoặc tự cắt qua chính nó.
- Splitter: when a cut leaves the model in one piece, a red line on the model shows the place that still holds it together.
  Splitter: khi vết cắt chưa tách được mẫu, một đường đỏ trên mẫu chỉ ra chỗ còn giữ hai bên dính lại.
- Splitter: a model made of separate closed pieces no longer gets a card saying it will not cut; one line says what is ready before you cut.
  Splitter: mẫu gồm nhiều mảnh kín rời nhau không còn bị báo là không cắt được; một dòng cho biết mẫu đã sẵn sàng trước khi cắt.
- Splitter, Export 3MF: every part is checked as the slicer will read it first; a wall too thin for the file's numbers is written with more digits, and a part that cannot be written is stopped with the reason.
  Splitter, Xuất 3MF: mỗi phần được kiểm tra trước theo cách slicer sẽ đọc; thành quá mỏng so với độ chính xác của tệp sẽ được ghi nhiều chữ số hơn, phần không ghi được sẽ bị dừng kèm lý do.
- Splitter: Hollow, Add peg, Grid, Base and Fit the bed work again on a model that needs a repair first (they stopped with a meaningless error); a failed Hollow or Auto Finish now really leaves everything as it was.
  Splitter: Làm rỗng, Thêm chốt, Lưới, Đế và Cho vừa bàn in lại chạy được với mẫu cần sửa trước (trước đây dừng với lỗi vô nghĩa); Làm rỗng hoặc Hoàn thiện tự động thất bại giờ thật sự giữ nguyên mọi thứ.
- Splitter: a loose fragment folded back into a part no longer touches the part beside it, which could weld the two together in the print.
  Splitter: mảnh rời được gộp lại vào một phần không còn chạm phần bên cạnh, điều có thể làm hai phần dính nhau khi in.
- Splitter: the check after a cut now runs after every kind of cut, knows a press fit from a fault, and says when pieces already overlapped before the cut.
  Splitter: bước kiểm tra sau khi cắt giờ chạy sau mọi kiểu cắt, phân biệt được khớp ép với lỗi, và cho biết khi các mảnh đã chồng lên nhau từ trước khi cắt.
- Reports: the report now says which part went wrong (the tool in use is chosen for you), takes pictures pasted with Ctrl+V, and carries Splitter's last messages and state; every Splitter error ends with a short code you can quote.
  Báo lỗi: báo lỗi giờ cho chọn chức năng bị lỗi (chọn sẵn công cụ đang dùng), nhận ảnh dán bằng Ctrl+V, và kèm các thông báo cùng trạng thái gần nhất của Splitter; mỗi lỗi của Splitter có một mã ngắn để bạn đọc cho mình.

## 1.4.0

- Splitter, Pins: the pin goes where you click, and a placed pin can be moved, made bigger or smaller, and given an exact radius and reach in mm; a magnet can be any size.
  Splitter, Chốt: chốt nằm đúng chỗ bạn bấm, chốt đã đặt có thể dời, làm to nhỏ và đặt bán kính, độ ăn sâu chính xác theo mm; nam châm có thể có cỡ bất kỳ.
- Splitter, Pins: new outlines (hexagon, square, tapered square, star, cross), loose Tenons with those outlines, and 1 to 12 pins on a face.
  Splitter, Chốt: thêm các hình dạng mới (lục giác, vuông, vuông côn, sao, chữ thập), chốt rời Tenon có các hình đó, và từ 1 đến 12 chốt trên một mặt.
- Splitter, Plane: start from X, Y, Z or the view, set Position and Angle, Swap the halves, and pick which separate areas a plane cuts.
  Splitter, Mặt phẳng: bắt đầu từ trục X, Y, Z hoặc hướng nhìn, đặt Vị trí và Góc, Đổi hai nửa, và chọn vùng riêng nào mặt phẳng sẽ cắt.
- Splitter, Draw: a stroke carries on across views from its loose end and closes when it comes back to its start.
  Splitter, Vẽ: nét vẽ tiếp tục qua nhiều góc nhìn từ đầu nét còn lơ lửng và khép lại khi quay về điểm đầu.
- Splitter: after a cut, carry on cutting one part (the others are set aside but kept for export), and Joint numbers cut the same number into both faces of every joint.
  Splitter: sau khi cắt, cắt tiếp một phần (các phần khác để sang bên nhưng vẫn được xuất), và Số mối ghép khắc cùng một số vào cả hai mặt của mỗi mối ghép.
- Splitter: a Mask for every cut tool (paint a part, hide the rest; the cut still uses the whole model), and Inspect & repair with Advanced repair and Separate the loose pieces.
  Splitter: Mặt nạ cho mọi công cụ cắt (tô một phần, ẩn phần còn lại; vết cắt vẫn dùng cả mẫu), và Kiểm tra & sửa với Sửa nâng cao và Tách các mảnh rời.
- Splitter: new tools Shapes & Boolean (cube, ball, tube, cone, ring; union, difference, intersect), Sculpt (smooth, flatten, inflate, deflate) and Moulds (a printable silicone mould box with lid, pour hole and air vents, or a jacket).
  Splitter: công cụ mới Hình khối & Boolean (lập phương, cầu, ống, nón, vòng; hợp, hiệu, giao), Điêu khắc (làm mịn, làm phẳng, phồng, xẹp) và Khuôn (hộp khuôn silicone in được có nắp, lỗ rót và lỗ thoát khí, hoặc khuôn áo).

## 1.3.1

- Splitter checks a model as it opens: if it is not a closed solid, a card says what is wrong and Repair it now fixes it; a cut that fails on a faulty model offers the repair and cuts again.
  Splitter kiểm tra mẫu ngay khi mở: nếu không phải khối kín, một thẻ cho biết lỗi và nút Sửa ngay sẽ sửa; vết cắt thất bại trên mẫu lỗi sẽ đề nghị sửa rồi cắt lại.
- Splitter: a heavy model is offered Reduce for cutting (Light, Balanced, Strong), so it cuts and paints faster; Undo brings full detail back.
  Splitter: mẫu nặng được đề nghị Giảm để cắt (Nhẹ, Cân bằng, Mạnh) để cắt và tô nhanh hơn; Hoàn tác đưa lại đầy đủ chi tiết.
- Splitter: a model saved in metres or inches gets a card to scale it, and cuts no longer fail on it with a puzzling message.
  Splitter: mẫu lưu theo mét hoặc inch có thẻ để chỉnh tỉ lệ, và không còn cắt lỗi với thông báo khó hiểu.
- Splitter: cuts run in the background with a card showing what is happening and for how long; Stop ends a cut, and the page no longer freezes.
  Splitter: việc cắt chạy nền với thẻ cho biết đang làm gì và bao lâu; nút Dừng kết thúc vết cắt, trang không còn bị đơ.
- Splitter: the left mouse button is always the tool; right-drag turns the view, middle-drag pans, the wheel zooms.
  Splitter: chuột trái luôn dành cho công cụ; kéo chuột phải để xoay, kéo chuột giữa để dời, con lăn để phóng to thu nhỏ.
- Splitter, Loop: drag the loop itself and it eases into place; dragged spots are pinned, right-click releases a pin, and Snap to edges pulls it into the nearest crease.
  Splitter, Vòng: kéo chính vòng cắt và nó giãn mềm vào chỗ; chỗ đã kéo được ghim, chuột phải để thả ghim, và Bám vào cạnh kéo vòng vào nếp gấp gần nhất.
- Splitter: Ctrl+Z undoes the last thing you did, a stray line included, and Ctrl+Shift+Z puts it back; Cut and Auto split open on their tools with none started.
  Splitter: Ctrl+Z hoàn tác việc vừa làm, kể cả đường cắt vẽ nhầm, và Ctrl+Shift+Z làm lại; Cắt và Tự chia mở ra danh sách công cụ, chưa bật công cụ nào.

## 1.3.0

- Splitter's cut tools all work the same way: 1 mark the cut, 2 adjust it, 3 Cut, with one Cut button; a card on top of the view says what to do next.
  Các công cụ cắt của Splitter giờ dùng chung một cách: 1 đánh dấu vết cắt, 2 chỉnh lại, 3 Cắt, với một nút Cắt duy nhất; một thẻ trên khung nhìn cho biết bước tiếp theo.
- Splitter: the Cut menu is Line, Loop, Paint, Curve, Add pins and Review. Curved & drafts is gone: Curve draws a curved cut you can still edit, Review holds cuts waiting to be built.
  Splitter: menu Cắt gồm Đường thẳng, Vòng, Tô vùng, Cắt cong, Thêm chốt và Xem lại. Bỏ Cắt cong & bản nháp: Cắt cong vẽ vết cắt cong vẫn sửa được, Xem lại giữ các vết cắt đang chờ dựng.
- Splitter, Add pins: cut without a pin, then click each cut face to put a pin there, any joint, with its size and length.
  Splitter, Thêm chốt: cắt không chốt, rồi bấm vào từng mặt cắt để đặt chốt ở đó, kiểu khớp nào cũng được, chỉnh cỡ và độ dài.
- Splitter: a Magnet joint makes a hole in each part for a bought disc magnet, 4x3 to 25x5 mm, so it sits flush.
  Splitter: khớp Nam châm khoét lỗ ở mỗi phần vừa nam châm tròn mua sẵn, từ 4x3 đến 25x5 mm, để nam châm nằm ngang mặt.
- Splitter: undo a cut and what you drew (line, loop, paint, shape or curve) comes back, ready to change and cut again.
  Splitter: hoàn tác một vết cắt thì những gì bạn đã vẽ (đường, vòng, vùng tô, hình hoặc đường cong) quay lại, sẵn sàng sửa và cắt lại.
- Splitter: Spread, beside the 3D view, pulls the parts apart to look at the cut faces and pins, and puts them back.
  Splitter: nút Tách ra cạnh khung 3D kéo các phần ra xa để xem mặt cắt và chốt, rồi ghép lại.
- Splitter, Paint: opens with the brush on, and when the painted part still touches the rest (a skirt frill on a leg) it marks the spot in red and says what to do.
  Splitter, Tô vùng: mở là bật cọ ngay, và khi phần đã tô còn chạm phần còn lại (diềm váy chạm chân) thì đánh dấu đỏ chỗ chạm và nói cách xử lý.
- Splitter, Loop: drag any point straight away, only that point moves, and the line runs where the points are. A loop that cannot part the model is no longer cut out as a patch on its own.
  Splitter, Vòng: kéo điểm nào cũng được ngay, chỉ điểm đó di chuyển, và đường cắt đi đúng qua các điểm. Vòng không tách được mẫu không còn tự bị khoét thành mảng.
- Fabrik's window no longer reacts to browser keys such as Ctrl+F, Ctrl+R and F5.
  Cửa sổ Fabrik không còn phản hồi các phím của trình duyệt như Ctrl+F, Ctrl+R và F5.

## 1.2.0

- Splitter has a new layout: all cut tools in one column on the left, Draw a cut (Line, Ring, Paint, Curved) and Auto split (Body parts, Fit the bed, Grid, By colour), and the model stays clear on a 1280 x 640 screen.
  Splitter có bố cục mới: mọi công cụ cắt nằm trong một cột bên trái, Vẽ vết cắt (Đường thẳng, Vòng, Tô vùng, Cong) và Tự chia (Phần cơ thể, Vừa bàn in, Lưới, Theo màu); mẫu vẫn thấy rõ trên màn hình 1280 x 640.
- Splitter, Paint: paint the piece you want to cut off with a brush or fill, Check my paint, then Cut from paint. When a cut can't be made, it says why in plain words and marks the stray patch.
  Splitter, Tô vùng: tô phần muốn cắt ra bằng cọ hoặc đổ màu, Kiểm tra vùng tô, rồi Cắt từ vùng tô. Khi không cắt được, Splitter nói rõ lý do và đánh dấu mảng tô bị lạc.
- Splitter: Auto everything cuts into body parts, fits them to the bed, numbers the parts and lays out the plates in one click, then tells you what it did. Turn on Review the cuts first to check each cut before it is made.
  Splitter: Tự động tất cả chia theo phần cơ thể, cho vừa bàn in, đánh số các phần và xếp lên bàn in chỉ với một lần bấm, rồi cho biết đã làm gì. Bật Xem lại các vết cắt trước để kiểm tra từng vết cắt trước khi cắt.
- Splitter: one Joints card under every cut tool, with a new Push-fit joint and a choice of cut face; a Spread the parts slider for every cut.
  Splitter: một thẻ Khớp nối chung dưới mọi công cụ cắt, thêm khớp Cắm khít và chọn mặt cắt; thanh Dãn các phần ra cho mọi vết cắt.
- Splitter: export an assembly guide (PDF) showing which part goes where.
  Splitter: xuất hướng dẫn lắp ráp (PDF) cho biết phần nào lắp vào đâu.
- Splitter: a model with a few open or flipped faces is repaired and cut, instead of failing with Not manifold; a warning before cutting catches wrong units and open models.
  Splitter: mẫu có vài mặt hở hoặc bị lật giờ được sửa rồi cắt, không còn báo lỗi Not manifold; một cảnh báo trước khi cắt phát hiện sai đơn vị và mẫu bị hở.
- Splitter: a cut that parts off a very small piece keeps it as a part, and joints no longer leave paper-thin slivers on the cut face.
  Splitter: vết cắt tách ra một mảnh rất nhỏ vẫn giữ mảnh đó thành một phần, và khớp nối không còn để lại lớp mỏng như giấy trên mặt cắt.
- Fabrik's window can no longer be made too small for the apps (1280 x 680 at 100% scaling), and it opens at least that big.
  Cửa sổ Fabrik không còn thu nhỏ quá mức cho các ứng dụng (1280 x 680 ở tỉ lệ 100%), và luôn mở ít nhất cỡ đó.
- Messages that came out half in English are now fully in Vietnamese.
  Các thông báo trước đây nửa tiếng Anh giờ đã hoàn toàn bằng tiếng Việt.

## 1.1.0

- Splitter, Loop and Cut & Pin: new setting Plan the pin automatically, off by default. Off, moving a point no longer makes you wait while the pin is planned again: press Plan pin when the cut is where you want it. Apply places the pin either way.
  Splitter, Vòng và Cut & Pin: thêm cài đặt Tự tính chốt, mặc định tắt. Khi tắt, di chuyển một điểm không còn phải chờ tính lại chốt: bấm Tính chốt khi đường cắt đã đúng chỗ. Áp dụng vẫn đặt chốt dù bật hay tắt.
- Splitter: the region colours in the parts preview (By limbs, By colour) now show clean regions on big models (over 700,000 triangles), instead of stripes all over the model.
  Splitter: màu các vùng khi xem trước (Theo tay chân, Theo màu) giờ hiện đúng từng vùng trên mẫu lớn (trên 700.000 tam giác), không còn bị sọc lốm đốm khắp mẫu.
- Splitter: colours on a painted model no longer get mixed up after you click on it.
  Splitter: màu trên mẫu đã tô không còn bị xáo trộn sau khi bấm vào mẫu.
- Updates install while a print is running: the printer carries on, and Spotter is back watching it a few seconds later.
  Cài bản cập nhật được cả khi máy đang in: máy vẫn in tiếp, vài giây sau Spotter lại theo dõi.
- The start page no longer has the Open all button.
  Trang đầu bỏ nút Mở tất cả.
- Pointing at a link no longer shows its address at the bottom of Fabrik's window.
  Rê chuột lên đường link không còn hiện địa chỉ ở góc dưới cửa sổ Fabrik.

## 1.0.1-nightly.1 (test build · bản thử)

- Splitter: the region colours in the parts preview (By limbs, By colour) now show clean regions on big models (over 700,000 triangles), instead of stripes all over the model.
  Splitter: màu các vùng khi xem trước (Theo tay chân, Theo màu) giờ hiện đúng từng vùng trên mẫu lớn (trên 700.000 tam giác), không còn bị sọc lốm đốm khắp mẫu.
- Updates install while a print is running: the printer carries on, and Spotter is back watching it a few seconds later.
  Cài bản cập nhật được cả khi máy đang in: máy vẫn in tiếp, vài giây sau Spotter lại theo dõi.
- The start page no longer has the Open all button.
  Trang đầu bỏ nút Mở tất cả.
- Pointing at a link no longer shows its address at the bottom of Fabrik's window.
  Rê chuột lên đường link không còn hiện địa chỉ ở góc dưới cửa sổ Fabrik.

## 1.0.0

- Maker, Splitter, Bracer and Spotter together in one window.
  Maker, Splitter, Bracer và Spotter chung một cửa sổ.
- Choose English or Tiếng Việt the first time you open it.
  Chọn English hoặc Tiếng Việt khi mở lần đầu.
- Spotter watches your printers and sends alerts to Telegram or email.
  Spotter theo dõi máy in và gửi thông báo qua Telegram hoặc email.
- Report a problem from any working page, then send the file to Derek.
  Báo lỗi từ bất kỳ trang làm việc nào, rồi gửi tệp cho Derek.
- Fabrik checks for a new version once a day and asks before installing.
  Fabrik kiểm tra bản mới mỗi ngày một lần và hỏi trước khi cài.
