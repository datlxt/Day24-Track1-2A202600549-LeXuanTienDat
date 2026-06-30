# Day 24 Lab - Case Study Hunt và Harm Map theo ngành

## Ngành được chọn

**Mobility / autonomous driving - xe tự lái và hệ thống hỗ trợ lái tự động.**

Lý do chọn: đây là ngành có mức rủi ro cao vì AI tác động trực tiếp đến an toàn vật lý. Nếu hệ thống nhận diện sai, phản ứng chậm hoặc khiến tài xế quá tin vào tự động hóa, hậu quả có thể là tai nạn, chấn thương hoặc tử vong.

## Chú thích thuật ngữ

| Thuật ngữ | Nghĩa dễ hiểu |
|---|---|
| Low | Rủi ro thấp, nếu sai thì ảnh hưởng nhẹ và dễ sửa. |
| Medium | Rủi ro trung bình, có hại thật nhưng vẫn còn khắc phục được. |
| High | Rủi ro cao, có thể gây mất tiền, mất cơ hội, rủi ro pháp lý hoặc ảnh hưởng nhiều người. |
| Critical | Rủi ro rất nghiêm trọng, có thể gây chấn thương, tử vong hoặc hậu quả khó đảo ngược. |
| Blast radius | Phạm vi ảnh hưởng khi lỗi xảy ra. Ví dụ: lỗi ảnh hưởng 1 xe thì nhỏ, lỗi ảnh hưởng hơn 2 triệu xe thì rất lớn. |
| Human review | Con người kiểm tra lại quyết định hoặc hành vi của AI. |
| Escalation | Cơ chế chuyển tình huống nguy hiểm cho con người hoặc bộ phận có trách nhiệm xử lý. |
| Fail-safe | Cơ chế an toàn dự phòng để hệ thống giảm nguy hiểm khi có lỗi. |
| Harm | Tác hại mà AI gây ra cho người dùng hoặc xã hội. |
| Injury | Tổn hại thể chất, ví dụ chấn thương hoặc tử vong. |
| NTSB | Ủy ban An toàn Giao thông Quốc gia của Mỹ, chuyên điều tra tai nạn giao thông nghiêm trọng. |
| NHTSA | Cơ quan Quản lý An toàn Giao thông Đường bộ Mỹ, phụ trách an toàn xe cơ giới và các đợt thu hồi/cập nhật an toàn. |
| DMV California | Cơ quan quản lý phương tiện của bang California, có quyền cấp hoặc đình chỉ giấy phép thử nghiệm xe tự lái. |

## 1. Industry Risk Snapshot

| Câu hỏi | Mức rủi ro | Vì sao? |
|---|---|---|
| Nếu AI sai, có thể gây hại thể chất không? | Critical - Rất nghiêm trọng | Xe tự lái và hệ thống hỗ trợ lái có thể điều khiển hoặc ảnh hưởng trực tiếp đến hành vi của xe trên đường. Lỗi nhận diện, lỗi dự đoán hoặc lỗi phanh có thể gây tai nạn. |
| AI có ảnh hưởng đến quyết định hệ trọng không? | Critical - Rất nghiêm trọng | AI có thể ảnh hưởng đến quyết định tăng tốc, phanh, chuyển làn, tránh người đi bộ hoặc yêu cầu tài xế can thiệp. Đây đều là quyết định liên quan trực tiếp đến an toàn. |
| Hệ thống có động tới dữ liệu nhạy cảm không? | High - Cao | Hệ thống có thể xử lý video đường phố, vị trí xe, hành vi lái xe, dữ liệu camera trong/ngoài xe và log hành trình. |
| Nếu sai, hậu quả có khó đảo ngược không? | Critical - Rất nghiêm trọng | Một tai nạn ngoài đời thật không thể hoàn tác. Hậu quả có thể là chấn thương, tử vong, kiện tụng, thu hồi sản phẩm hoặc đình chỉ vận hành. |
| Nếu triển khai rộng, phạm vi ảnh hưởng có lớn không? | High - Cao | Cùng một lỗi phần mềm có thể ảnh hưởng đến hàng trăm, hàng nghìn hoặc hàng triệu xe nếu hệ thống được triển khai rộng. |
| Có cần con người kiểm tra hoặc can thiệp khi nguy hiểm không? | Critical - Rất nghiêm trọng | Cần có cơ chế an toàn dự phòng, giám sát của tài xế hoặc người vận hành, quy trình chuyển tình huống nguy hiểm cho con người và dừng vận hành khi có sự cố nghiêm trọng. |
| Risk profile tổng thể của ngành | Critical - Rất nghiêm trọng | Rủi ro tổng thể rất cao vì tác hại chính là an toàn vật lý, có thể xảy ra trong môi trường giao thông phức tạp và khó dự đoán. |

## 2. Brief Case 1 - Vụ tai nạn xe tự lái Uber năm 2018

| Mục | Nội dung |
|---|---|
| Tên case | Uber self-driving fatal crash in Tempe, Arizona |
| Ngành | Mobility / autonomous driving - xe tự lái |
| Tổ chức / sản phẩm | Xe thử nghiệm tự lái của Uber Advanced Technologies Group |
| AI được dùng để làm gì? | Xe dùng cảm biến và hệ thống lái tự động để nhận diện môi trường, dự đoán tình huống và điều khiển xe. |
| Thời điểm | Ngày 18/03/2018; NTSB công bố báo cáo cuối vào năm 2019. |
| Case xảy ra chuyện gì? | Một xe tự lái thử nghiệm của Uber tông vào một người đi bộ đang dắt xe đạp qua đường ở Tempe, Arizona. NTSB kết luận nguyên nhân liên quan đến việc safety driver, tức người lái an toàn ngồi trong xe thử nghiệm, không giám sát đúng mức và Uber có quy trình quản lý rủi ro an toàn chưa đầy đủ. |
| Ai bị ảnh hưởng? | Người đi bộ, safety driver/người lái an toàn, Uber, cơ quan quản lý và cộng đồng tham gia giao thông. |
| Số liệu chính | 1 người đi bộ tử vong; xe đang chạy khoảng 39 mph, tương đương khoảng 63 km/h, trước va chạm theo tài liệu điều tra của NTSB. |
| Fact có nguồn | NTSB mô tả đây là vụ va chạm chết người liên quan đến xe thử nghiệm automated driving system của Uber tại Tempe, Arizona. |
| Nguồn 1 | NTSB, "Collision Between Vehicle Controlled by Developmental Automated Driving System and Pedestrian", accident report HWY18MH010: https://www.ntsb.gov/investigations/Pages/HWY18MH010.aspx |
| Nguồn 2 | NTSB public board meeting materials về Uber crash, 2019: https://www.ntsb.gov/news/events/Pages/2019-HWY18MH010-BMG.aspx |
| Độ tin cậy của nguồn | Nguồn chính thức. NTSB là cơ quan điều tra an toàn giao thông độc lập của Mỹ. |

## 3. Harm Map Worksheet 1 - Vụ tai nạn xe tự lái Uber

| Thời điểm rủi ro cao | Ai bị ảnh hưởng? | Kiểu lỗi | Lỗi bắt đầu ở lớp nào? | Tác hại xảy ra | Nhóm tác hại | Severity | Scale | Probability | Frequency | Vì sao? |
|---|---|---|---|---|---|---|---|---|---|---|
| Xe tự lái gặp người đi bộ qua đường vào ban đêm | Người đi bộ, người lái an toàn, Uber, người tham gia giao thông | Escalation failure / detection failure - không phát hiện hoặc không chuyển tình huống nguy hiểm kịp thời | Model + Safety + UX | Hệ thống không tránh được người đi bộ kịp thời; người lái an toàn cũng không can thiệp kịp | Injury - tổn hại thể chất | Critical - rất nghiêm trọng | Low - thấp | Medium - trung bình | Low - thấp | Severity là Critical vì đã có tử vong. Scale của case riêng lẻ là Low vì đây là một vụ cụ thể, nhưng nếu cùng loại lỗi được triển khai rộng thì phạm vi ảnh hưởng có thể tăng. Probability là Medium vì môi trường đường thật có nhiều tình huống khó dự đoán. |

## 4. Brief Case 2 - Tesla Autopilot / Autosteer Recall 2023

| Mục | Nội dung |
|---|---|
| Tên case | Tesla Autopilot Autosteer recall |
| Ngành | Mobility / autonomous driving - xe tự lái và hỗ trợ lái tự động |
| Tổ chức / sản phẩm | Tesla Autopilot / Autosteer |
| AI được dùng để làm gì? | Hệ thống hỗ trợ lái giúp xe giữ làn, điều khiển tốc độ và hỗ trợ tài xế trong một số điều kiện đường. |
| Thời điểm | Tháng 12/2023 có đợt recall, tức thu hồi/cập nhật an toàn; NHTSA tiếp tục theo dõi hiệu quả biện pháp khắc phục trong năm 2024. |
| Case xảy ra chuyện gì? | NHTSA xác định phần kiểm soát của Autosteer có thể không đủ để ngăn tài xế sử dụng sai trong một số tình huống. Tesla phải thực hiện recall bằng cập nhật phần mềm qua mạng để tăng cảnh báo và giới hạn sử dụng. |
| Ai bị ảnh hưởng? | Tài xế Tesla, hành khách, người đi đường, cơ quan quản lý và Tesla. |
| Số liệu chính | Đợt recall ảnh hưởng khoảng 2,031,220 xe Tesla tại Mỹ theo NHTSA recall 23V838. |
| Fact có nguồn | NHTSA cho biết đợt recall liên quan đến việc cơ chế kiểm soát của Autosteer có thể không đủ để ngăn tài xế sử dụng sai hệ thống. |
| Nguồn 1 | NHTSA recall 23V838000, Tesla Autosteer: https://www.nhtsa.gov/recalls?nhtsaId=23V838000 |
| Nguồn 2 | NHTSA consumer alert về Tesla Autosteer recall, 13/12/2023: https://www.nhtsa.gov/press-releases/consumer-alert-important-tesla-recall-autosteer |
| Độ tin cậy của nguồn | Nguồn chính thức. NHTSA là cơ quan quản lý an toàn giao thông đường bộ của Mỹ. |

## 5. Harm Map Worksheet 2 - Tesla Autopilot / Autosteer

| Thời điểm rủi ro cao | Ai bị ảnh hưởng? | Kiểu lỗi | Lỗi bắt đầu ở lớp nào? | Tác hại xảy ra | Nhóm tác hại | Severity | Scale | Probability | Frequency | Vì sao? |
|---|---|---|---|---|---|---|---|---|---|---|
| Tài xế bật Autosteer trong điều kiện không phù hợp hoặc không tập trung giám sát | Tài xế, hành khách, người đi đường | Over-reliance / escalation failure - quá tin vào hệ thống hoặc không chuyển quyền kiểm soát kịp thời | UX + Safety | Tài xế quá tin vào hệ thống và không can thiệp khi hệ thống cần con người chịu trách nhiệm | Injury - tổn hại thể chất | Critical - rất nghiêm trọng | High - cao | Medium - trung bình | Medium - trung bình | Severity là Critical vì tai nạn giao thông có thể gây tử vong. Scale là High vì recall ảnh hưởng hơn 2 triệu xe. Probability và Frequency là Medium vì việc sử dụng sai có thể lặp lại nếu thiết kế cảnh báo và giới hạn sử dụng chưa đủ mạnh. |

## 6. Brief Case 3 - Cruise Robotaxi Suspension 2023

| Mục | Nội dung |
|---|---|
| Tên case | Vụ robotaxi Cruise kéo lê người đi bộ sau va chạm |
| Ngành | Mobility / autonomous driving - xe tự lái |
| Tổ chức / sản phẩm | Cruise LLC robotaxi |
| AI được dùng để làm gì? | Robotaxi tự lái vận chuyển hành khách trong thành phố mà không có tài xế con người trong xe. |
| Thời điểm | Ngày 02/10/2023 xảy ra sự cố; ngày 24/10/2023 California DMV đình chỉ giấy phép của Cruise; tháng 11/2023 Cruise recall một nhóm xe. |
| Case xảy ra chuyện gì? | Sau khi một người đi bộ bị xe khác tông văng vào đường đi của robotaxi Cruise, xe Cruise va chạm với người này và thực hiện thao tác tấp vào lề, kéo người đi bộ thêm một đoạn. California DMV đình chỉ giấy phép vì cho rằng xe Cruise tạo ra rủi ro không hợp lý cho an toàn công cộng. |
| Ai bị ảnh hưởng? | Người đi bộ, hành khách robotaxi, người tham gia giao thông, Cruise và cơ quan quản lý thành phố/bang. |
| Số liệu chính | Cruise recall 950 xe để sửa hành vi sau va chạm; California DMV đình chỉ giấy phép thử nghiệm không người lái và giấy phép triển khai của Cruise tại California. |
| Fact có nguồn | California DMV cho biết việc đình chỉ dựa trên rủi ro không hợp lý đối với an toàn công cộng. |
| Nguồn 1 | California DMV statement on Cruise LLC suspension, 24/10/2023: https://www.dmv.ca.gov/portal/news-and-media/dmv-statement-on-cruise-llc-suspension/ |
| Nguồn 2 | NHTSA recall 23E086000, Cruise automated driving system post-collision response: https://www.nhtsa.gov/recalls?nhtsaId=23E086000 |
| Độ tin cậy của nguồn | Nguồn chính thức. DMV là cơ quan cấp/đình chỉ giấy phép tại California; NHTSA là cơ quan quản lý các đợt thu hồi/cập nhật an toàn xe cơ giới. |

## 7. Harm Map Worksheet 3 - Cruise Robotaxi

| Thời điểm rủi ro cao | Ai bị ảnh hưởng? | Kiểu lỗi | Lỗi bắt đầu ở lớp nào? | Tác hại xảy ra | Nhóm tác hại | Severity | Scale | Probability | Frequency | Vì sao? |
|---|---|---|---|---|---|---|---|---|---|---|
| Robotaxi xử lý tình huống sau va chạm với người đi bộ | Người đi bộ, hành khách, người tham gia giao thông, Cruise | Safety failure / escalation failure - lỗi an toàn hoặc không xử lý tình huống nguy hiểm đúng cách | Safety + Model | Xe thực hiện hành vi sau va chạm không an toàn, làm tác hại nặng hơn và dẫn đến đình chỉ vận hành | Injury - tổn hại thể chất | Critical - rất nghiêm trọng | Medium - trung bình | Low - thấp | Low - thấp | Severity là Critical vì liên quan đến người bị thương ngoài đường. Scale là Medium vì recall ảnh hưởng 950 xe và giấy phép bị đình chỉ. Probability/Frequency là Low trong case cụ thể, nhưng vẫn cần xử lý rất nghiêm vì đây là tình huống hiếm có hậu quả lớn. |

## 8. Pattern rủi ro của ngành

Trong ngành Mobility / autonomous driving, tác hại nghiêm trọng nhất là **tổn hại thể chất** vì AI tác động trực tiếp đến chuyển động của xe trong môi trường thật. Pattern lặp lại trong 3 case là hệ thống tự động không xử lý tốt tình huống biên, trong khi con người hoặc người vận hành không can thiệp kịp.

Các kiểu lỗi hay gặp là:

- **Detection failure**: hệ thống không nhận diện đúng người đi bộ, vật cản hoặc tình huống nguy hiểm.
- **Over-reliance**: tài xế quá tin vào hệ thống hỗ trợ lái.
- **Escalation failure**: hệ thống không chuyển tình huống nguy hiểm cho con người xử lý kịp thời.

Lỗi thường bắt đầu ở ba lớp: **Model**, **Safety** và **UX**. Model phải nhận diện đường thật chính xác, safety layer phải có cơ chế an toàn dự phòng, còn UX phải không làm tài xế hiểu nhầm rằng hệ thống có thể tự lái hoàn toàn trong mọi tình huống.

Nếu là team sản phẩm, việc cần sửa trước là giới hạn khu vực/điều kiện được phép vận hành, tăng cơ chế phát hiện sử dụng sai, yêu cầu con người giám sát rõ ràng hơn và có quy trình dừng triển khai khi xuất hiện sự cố nghiêm trọng. Với ngành này, tiêu chuẩn để được đưa ra thị trường phải cao hơn các ứng dụng AI thông thường vì sai sót có thể gây hậu quả vật lý khó đảo ngược.

## 9. Bảng so sánh risk profile giữa các ngành

| Ngành | Tác hại dễ gặp nhất | Kiểu lỗi hay lặp lại | Lỗi thường bắt đầu ở lớp nào? | Risk profile tổng thể | Vì sao? |
|---|---|---|---|---|---|
| HR / tuyển dụng | Mất cơ hội việc làm, tổn hại nhân phẩm | Bias / fairness - thiên vị hoặc không công bằng | Model + Data | High - cao | AI có thể loại ứng viên sai, tạo bất công bằng và gây rủi ro pháp lý. |
| Giáo dục / AI tutor | Thông tin sai, phụ thuộc quá mức vào AI | Hallucination / over-reliance - bịa thông tin hoặc quá tin AI | Model + UX | Medium / High - trung bình đến cao | Học sinh có thể học sai, quá phụ thuộc vào AI, nhưng tác hại thường ít tức thời hơn y tế hoặc xe tự lái. |
| Y tế / symptom checker / health assistant | Tổn hại thể chất, chậm can thiệp, mất quyền riêng tư | Harmful advice / hallucination - lời khuyên nguy hiểm hoặc thông tin bịa | Safety + Model | Critical - rất nghiêm trọng | Lỗi AI có thể làm chậm điều trị, khuyên sai về sức khỏe và xử lý dữ liệu rất nhạy cảm. |
| Mobility / autonomous driving | Tổn hại thể chất | Detection failure / escalation failure / over-reliance | Model + Safety + UX | Critical - rất nghiêm trọng | AI liên quan trực tiếp đến xe trên đường, có thể gây tai nạn và hậu quả khó đảo ngược. |
| Media / news / social / political assistant | Thông tin sai, thao túng dư luận, mất niềm tin công chúng | Hallucination / manipulation - bịa thông tin hoặc thao túng | Model + Grounding | High - cao | Nội dung sai có thể lan rộng, ảnh hưởng niềm tin công chúng và quyết định chính trị/xã hội. |
| Content creator | Vi phạm bản quyền, ảnh hưởng danh tiếng, lạm dụng nội dung giả | Misuse / bias / hallucination - dùng sai mục đích, thiên vị hoặc bịa thông tin | Model + Policy | Medium / High - trung bình đến cao | Rủi ro về bản quyền, danh tiếng và deepfake cao, nhưng thường ít gây tổn hại vật lý trực tiếp. |

## 10. Nguồn tham khảo

- NTSB, Uber automated test vehicle crash investigation HWY18MH010: https://www.ntsb.gov/investigations/Pages/HWY18MH010.aspx
- NTSB, public board meeting materials for Uber crash: https://www.ntsb.gov/news/events/Pages/2019-HWY18MH010-BMG.aspx
- NHTSA recall 23V838000, Tesla Autosteer: https://www.nhtsa.gov/recalls?nhtsaId=23V838000
- NHTSA consumer alert, Tesla Autosteer recall: https://www.nhtsa.gov/press-releases/consumer-alert-important-tesla-recall-autosteer
- California DMV statement on Cruise LLC suspension: https://www.dmv.ca.gov/portal/news-and-media/dmv-statement-on-cruise-llc-suspension/
- NHTSA recall 23E086000, Cruise automated driving system post-collision response: https://www.nhtsa.gov/recalls?nhtsaId=23E086000
