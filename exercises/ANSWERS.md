# Bài làm Ngày 27 · FinOps

Họ tên: Nguyễn Phi Hoàng
Mã sinh viên: 2A202603952

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Per call: Haiku $0.0005 so với Sonnet $0.0100 → rẻ hơn **20 lần**. Per resolved ticket: Haiku $0.6486 so với Sonnet $0.1652 → **đắt hơn ~3,9 lần**. Term chiếm phần lớn cost của B là **human escalation**: 30 ticket không resolve × $1.50 = $45 trên tổng $45.4 (~99% tổng cost).
2. Với chi phí escalation **h ≈ $0.085/ticket** thì A và B hoà nhau (cùng $0.0422/resolved ticket). Dưới mức đó Haiku rẻ hơn, trên mức đó Sonnet rẻ hơn.
3. "Requests served" và "per token" bỏ qua hai thứ: tỉ lệ resolve (model rẻ có thể để lại nhiều ticket hơn cho người xử lý) và chi phí ẩn (human escalation, retry). Đo theo đơn vị sai khiến đội vận hành chọn model rẻ per call nhưng đắt per **outcome**, đúng cái FinOps cần quản.

## Bài 2 · Visibility & attribution

1. Tenant tốn nhất: **acme, $0.1320 (40.8%)**. Nhóm `(untagged)` chiếm $0.0270 (8.3%) — đứng thứ 4, lớn hơn cả tenant nhỏ nhất; nếu không đẩy tag về 0, 8.3% spend không quy được cho ai và câu trả lời "ai tốn nhất" chỉ đúng trong 91.7% số tiền.
2. Gateway **auto-điền tag trước, từ chối sau**: `user_id` lấy từ phiên đăng nhập (gateway luôn biết), `feature` gắn mặc định theo endpoint gọi, `model` luôn có trong request. Chỉ từ chối request khi vẫn thiếu sau khi auto-fill — request hợp lệ không bao giờ bị chặn nhầm, `untagged_share` về 0.
3. Bắt đầu bằng **showback**: cho tenant thấy số liệu mà chưa trừ tiền, xây niềm tin vào cách đo trước. Rủi ro: tenant coi nhẹ báo cáo vì không bị trừ tiền → không thay đổi hành vi; nếu tag sai thì còn đổ lỗi lẫn nhau về số liệu.

## Bài 3 · Routing & cascade theo Pareto

1. Gate 90% chọn **ngưỡng 0.6** (resolution 90.5%, $0.00199/resolved ticket) so với gọi thẳng Sonnet $0.00819/resolved → tiết kiệm **~76%** cost per resolved ticket.
2. Với `human_cost_usd=1.5`, ngưỡng tối ưu nhảy lên **1.0** (escalate gần hết sang Sonnet, resolution 98.3%). Vì một ticket không resolve tốn $1.5 — gấp nhiều lần một call Sonnet thêm, nên giữ Haiku xử lý trước không còn có lời; thậm chí ngưỡng 1.0 ($0.03454) còn đắt hơn gọi thẳng Sonnet ($0.03413) vì mọi ticket trả cả hai lần.
3. **Ngưỡng 1.0**: $0.00860/resolved > $0.00819 gọi thẳng Sonnet. Cơ chế: mọi ticket đều trả call Haiku **và** call Sonnet, trong khi câu trả lời Haiku bị vứt — tiền Haiku thành phí chết.
4. Tập eval là giả lập (seed cố định, phân bố easy/hard giả định). Trước production cần: chạy lại trên tập eval **thật** lấy từ log production, đo thêm phân phối confidence thật (không phải uniform giả lập), kiểm SLO latency/TTFT như bài 7, và rollout theo giai đoạn (canary) để bắt drift.

## Bài 4 · Prompt caching

1. Hoà vốn: TTL 5m **20.8%**, TTL 1h **51.3%** (write premium 2x). Nên trả TTL 1h khi traffic lặp lại prefix trong hơn 1 giờ (agent chạy session dài, batch xử lý theo giờ) và hit rate thực tế vượt 51.3% nhờ khoảng lặp dài hơn.
2. Order ID đứng đầu prompt làm segment đầu tiên **khác nhau với mỗi đơn** → khoá cache khác nhau cho từng request → miss gần hết (8/10 miss) và mỗi miss vẫn phải trả write premium 1.25× trên phần prefix: vừa mất hit vừa trả thêm tiền.
3. Sau cache (hit 80%): $0.01004/request, trong đó output = 500 tokens × $10/MTok = $0.005 → chiếm **~50%**. Đòn bẩy tiếp theo: giảm output tokens — cắt reasoning/output dài, trả ngắn gọn hơn, hoặc đẩy phần việc sang model rẻ hơn.
4. (Tuỳ chọn) Không chạy trong bài nộp này vì cần môi trường llama.cpp; dự kiến layout ổn định trước cho hit rate cao và TTFT thấp hơn đáng kể nhờ decode cached prefix.

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng 0.85: 8 hits, trong đó **7 false → false-hit rate 88%**. Hậu quả cho khách: hỏi về đơn #48291 nhưng nhận đáp án của đơn #48213 — khách bị **trả sai thông tin về đơn hàng/refund của người khác**, mất niềm tin và có thể khiếu nại.
2. Ở ngưỡng 0.95 bảng quét cho **0 hit**: near-miss (chỉ khác một mã) vẫn tương tự đủ cao, tăng ngưỡng giết sạch **cả** paraphrase đúng → cache vô dụng. Ngưỡng không phân biệt được "khác entity" với "diễn đạt khác".
3. Entity guard bỏ sót khác biệt **không mang số**: phủ định ("còn" vs "hết"), ngày tháng viết bằng chữ ("ba ngày" vs "bảy ngày"), so sánh ("trên" vs "dưới"), thay đổi ý nghĩa mà câu chữ vẫn gần giống hệt.
4. Embedding thật cho paraphrase điểm cao hơn **nhiều hơn** so với near-miss (near-miss vốn đã rất giống nhau về mặt ký tự/ý nghĩa) → hai nhóm tách ra xa hơn, chọn ngưỡng phân biệt dễ hơn → bẫy **nhẹ đi**. Chưa đo số cụ thể vì bài nộp chạy offline không có API key.

## Bài 6 · Log sampling

1. Giảm **5.9x** (50,000 → 8,538 log; $2.10 → $0.36/ngày cho 1M log 4KB). Thấp hơn "10–100×" trên slide vì policy bắt buộc giữ 100% trace có ERROR/WARN (≈7% trace), chậm (3%) và đắt (1%) — phần "phải giữ" chiếm tỷ trọng lớn trong bộ giả lập; 10–100× chỉ đạt khi phần trace bình thường được cắt áp sát 0%.
2. Dùng chung một `bucket(trace_id)` để quyết định **nguyên trace một thể**: tung đồng xu riêng từng log sẽ xé trace thành mảnh — mất context giữa các bước, trace không debug lại được, và tỉ lệ giữ không còn nhất quán theo trace.
3. Head sampling quyết định **ngay khi log bắt đầu**, khi chưa biết trace nào sẽ chậm hơn 10s hay tốn hơn $1 (chỉ biết khi trace kết thúc) → bỏ sót đúng các outlier cần giữ nhất. Hai luật này bắt buộc tail sampling.
4. Bật **cửa sổ debug có thời hạn**: nâng rate INFO lên 100% trong 1 giờ khi đội debug cần, rồi trả về 10%; hoặc giữ 10% nhưng hạ resolution (bỏ field payload lớn) cho trace thường. Ngân sách không vỡ vì tăng có thời hạn và có giới hạn.

## Bài 7 · Cut-validation gate

1. Rẻ nhất: **100% Haiku (−94%)** — bị loại vì eval 0.818 dưới ngưỡng tối thiểu VÀ giảm >0.05 so với baseline (0.920): cắt mà hỏng chất lượng thì tiết kiệm không tính.
2. Scale-to-zero giữ nguyên eval (0.920) nhưng p95 TTFT 8,900ms vượt SLO vì cold start. Giữ phần lớn tiết kiệm mà vẫn qua SLO: **scale-to-minimum thay vì to-zero** (giữ 1 replica warm cho giờ thấp điểm), hoặc pre-wake instance theo dự báo traffic trước ca cao điểm tiếp theo.
3. `cut_prefix_order_id_first` bật cache nhưng layout phá prefix → cost **tăng +11%**. Gate phải fail khi cost không giảm, vì nếu để pass, một thay đổi làm đắt hơn vẫn được coi là "lần cắt thành công" — gate tồn tại để chứng minh tiết kiệm là thật.
4. Gắn script vào **CI/CD như bước bắt buộc trước khi merge thay đổi cấu hình router/model**, và chạy lại trước mỗi rollout cấu hình mới ra production. Quyền override: chỉ on-call lead/owner FinOps, kèm lý do ghi vào ticket để audit — không ai tự override được ở tầng dev.
