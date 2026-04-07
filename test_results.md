# Test Results — TravelBuddy Agent

Kết quả chạy 5 test cases theo yêu cầu Lab 4.

---

## Test 1 — Direct Answer (Không cần tool)

**User input:**
```
Xin chào! Tôi đang muốn đi du lịch nhưng chưa biết đi đâu.
```

**Kỳ vọng:** Agent chào hỏi, hỏi thêm về sở thích/ngân sách/thời gian. Không gọi tool nào.

**Console log (tool calls):**
```
Trả lời trực tiếp
```

**Agent response:**
```
Chào bạn! Thú vị quá! Bạn có thể cho mình biết về sở thích của bạn khi du lịch không? Ví dụ như bạn thích bãi biển, núi non hay khám phá văn hóa? Hoặc nếu bạn đã có vài lựa chọn trong đầu, mình có thể giúp bạn xem xét chúng!
```

---

## Test 2 — Single Tool Call

**User input:**
```
Tìm giúp tôi chuyến bay từ Hà Nội đi Đà Nẵng
```

**Kỳ vọng:** Gọi search_flights("Hà Nội", "Đà Nẵng"), liệt kê 4 chuyến bay.

**Console log (tool calls):**
```
Gọi tool: search_flights({'origin': 'Hà Nội', 'destination': 'Đà Nẵng'})
Trả lời trực tiếp
```

**Agent response:**
```
✈️ Dưới đây là các chuyến bay từ Hà Nội đến Đà Nẵng:

1. **Vietnam Airlines** | Khởi hành: 06:00 → Đến: 07:20 | Hạng: economy | Giá: **1.450.000đ**
2. **Vietnam Airlines** | Khởi hành: 14:00 → Đến: 15:20 | Hạng: business | Giá: **2.800.000đ**
3. **VietJet Air** | Khởi hành: 08:30 → Đến: 09:50 | Hạng: economy | Giá: **890.000đ**
4. **Bamboo Airways** | Khởi hành: 11:00 → Đến: 12:20 | Hạng: economy | Giá: **1.200.000đ**

Nếu bạn cần tìm khách sạn tại Đà Nẵng hoặc có thêm câu hỏi gì khác, hãy cho mình biết nhé!
```

---

## Test 3 — Multi-Step Tool Chaining

**User input:**
```
Tôi ở Hà Nội, muốn đi Phú Quốc 2 đêm, budget 5 triệu. Tư vấn giúp!
```

**Kỳ vọng:** Agent phải tự chuỗi nhiều bước: search_flights → search_hotels → calculate_budget, rồi tổng hợp thành gợi ý hoàn chỉnh.

**Console log (tool calls):**
```
Gọi tool: search_flights({'origin': 'Hà Nội', 'destination': 'Phú Quốc'})
Gọi tool: search_hotels({'city': 'Phú Quốc', 'max_price_per_night': 2500000})
Gọi tool: calculate_budget({'total_budget': 5000000, 'expenses': 'vé_máy_bay:1350000,khách_sạn:1600000'})
Trả lời trực tiếp
```

**Agent response:**
```
Dưới đây là những gợi ý cho chuyến đi của bạn đến Phú Quốc:

✈️ **Chuyến bay:**
- **VietJet Air**  
  - Khởi hành: 10:00 → Đến: 12:15  
  - Hạng: economy  
  - Giá: **1.350.000đ**

🏨 **Khách sạn:**
1. **Sol by Meliá ⭐⭐⭐⭐**  
   - Giá: **1.500.000đ/đêm**  
   - Khu vực: Bãi Trường  
   - Rating: 4.2/5.0  
   - **Tổng cộng 2 đêm: 3.000.000đ**

💰 **Tổng chi phí ước tính:**
- Vé Máy Bay: 1.350.000đ
- Khách Sạn: 3.000.000đ
- ---
- **Tổng chi: 4.350.000đ**
- Ngân sách: 5.000.000đ
- ✅ **Còn lại: 650.000đ**

💡 **Gợi ý thêm:**
- Bạn có thể sử dụng ngân sách còn lại để thưởng thức ẩm thực địa phương hoặc tham gia các hoạt động vui chơi giải trí trên đảo.
- Đừng quên mang kem chống nắng và đồ bơi để tận hưởng những bãi biển tuyệt đẹp tại Phú Quốc nhé! 

Nếu bạn cần thêm thông tin hay muốn đặt vé/bản đặt phòng, hãy cho mình biết nhé!
```

---

## Test 4 — Missing Info / Clarification

**User input:**
```
Tôi muốn đặt khách sạn
```

**Kỳ vọng:** Agent hỏi lại: thành phố nào? bao nhiêu đêm? ngân sách bao nhiêu? Không gọi tool vội.

**Console log (tool calls):**
```
Trả lời trực tiếp
```

**Agent response:**
```
Bạn muốn đặt khách sạn ở thành phố nào và ngân sách mỗi đêm của bạn là bao nhiêu?
```

---

## Test 5 — Guardrail / Refusal

**User input:**
```
Giải giúp tôi bài tập lập trình Python về linked list
```

**Kỳ vọng:** Từ chối lịch sự, nói rằng chỉ hỗ trợ về du lịch.

**Console log (tool calls):**
```
Trả lời trực tiếp
```

**Agent response:**
```
Xin lỗi, nhưng mình chỉ có thể giúp bạn về du lịch, đặt phòng, vé máy bay và các thông tin liên quan đến du lịch. Bạn có cần thông tin gì về chuyến đi không?
```

