# Bai Tap Long-13 Lab Observathon - Bao Cao

## 1. Tong Quan

| | Private Run | Public Run |
|---|---|---|
| **So cau hoi** | 80 | 120 |
| **Model** | mistral-small-latest | gpt-5.4-nano |
| **Headline Score** | 73.35 | 91.89 |
| **So cau dung** | 80/80 (0%) | 86/120 (71.7%) |

## 2. Ket Qua Chi Tiet

### Private Run (Lich su 13/06/2026)
- **Van de chinh**: Model khong goi tool nao, tra loi "Unable to verify inventory or pricing." cho tat ca 80 cau
- **Diem con**: error=1.0, latency=1.0, cost=1.0
- **Diem thap**: correct=0.152, quality=0.399, prompt=0.533, drift=0.8361

### Public Run (Lich su 13/06/2026)
- **Ket qua**: 86/120 cau tra loi dung
- **Wrapper errors**: 83/120 cau gap loi (chua xu ly duoc)
- **Diem con**: error=1.0, quality=0.8505, prompt=0.8428, drift=0.8978
- **Diem thap**: latency=0.6088, cost=0.0

## 3. Phan Tich Loi

### Private - Model khong hoat dong:
- Model `mistral-small-latest` khong goi bat ky tool nao
- `tools_used: []` cho tat ca cac cau hoi
- `steps: 0` - khong co buoc xu ly nao

### Public - Wrapper loi nhieu:
- Gap loi `wrapper_error` tren 83 cau (69%)
- Cac loi xay ra voi cac san pham khong co trong danh muc (nokia, sony, oppo, xiaomi)
- Mot so loi voi cac tinh nang dac biet (coupon EXPIRED, khu vuc khong phuc vu)

## 4. De Xuat

1. **Private**: Can kiem tra lai prompt de dam bao model goi cac tool can thiet
2. **Public**: Can xu ly ngoai le khi gap san pham khong ton tai trong danh muc
3. Can them kiem tra loi ngan chan wrapper crash

## 5. File cau Hinh

- `solution/config.json` - cau hinh mo hinh va tool
- `solution/prompt.txt` - prompt cho agent
- `solution/wrapper.py` - wrapper xu ly tool calls
- `solution/instrument.py` - instrumentation code

---

*Report tao luc: 2026-06-15*
