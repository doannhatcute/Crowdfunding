# Crowdfunding Smart Contract

Dự án xây dựng hợp đồng thông minh gọi vốn cộng đồng trên Ethereum, có mục tiêu và thời hạn.

**Công nghệ:** Solidity 0.8.34, Remix IDE · **Mã nguồn:** [`Crowdfunding.sol`](Crowdfunding.sol)

## 1. Bài toán và giải pháp

Gọi vốn truyền thống buộc người góp phải tin tưởng bên trung gian giữ tiền. Hợp đồng thông minh thay thế vai trò này: tiền được giữ trong contract và chỉ được giải ngân hoặc hoàn trả theo quy tắc đã lập trình.

## 2. Vai trò và quyền hạn

| Vai trò | Được phép | Không được phép |
| --- | --- | --- |
| Chủ dự án | Rút quỹ khi thành công; hủy chiến dịch | Tự góp bằng ví triển khai |
| Người góp | Góp vốn; nhận hoàn tiền | Rút quỹ; hủy chiến dịch |

## 3. Quy tắc nghiệp vụ

1. Mục tiêu và thời hạn được cố định khi triển khai; mục tiêu lớn hơn 0, thời lượng tối đa 365 ngày.
2. Chỉ nhận góp vốn (lớn hơn 0) khi còn hạn và chiến dịch chưa bị hủy.
3. Chủ dự án rút quỹ một lần, khi đã hết hạn, đạt mục tiêu và chưa hủy.
4. Chủ dự án chỉ được hủy khi còn hạn và chưa đạt mục tiêu.
5. Người góp được hoàn tiền khi chiến dịch bị hủy, hoặc hết hạn mà không đạt mục tiêu.

## 4. Quy trình

```mermaid
stateDiagram-v2
    [*] --> DangGoiVon: Triển khai
    DangGoiVon --> ThanhCong: Hết hạn, đạt mục tiêu
    DangGoiVon --> ThatBai: Hết hạn, không đạt
    DangGoiVon --> DaHuy: Chủ dự án hủy
    ThanhCong --> DaRutQuy: withdraw()
    ThatBai --> HoanTien: refund()
    DaHuy --> HoanTien: refund()
```

## 5. Phân tích rủi ro bảo mật

| Rủi ro | Hậu quả | Biện pháp kiểm soát |
| --- | --- | --- |
| Reentrancy | Rút cạn quỹ | Mẫu Checks – Effects – Interactions và `nonReentrant` |
| Truy cập trái phép | Người lạ rút quỹ hoặc hủy | `onlyOwner` |
| Ép ETH vào contract | Giả đạt mục tiêu | Tính theo `totalRaised`, không theo số dư |
| Rút hoặc hoàn tiền hai lần | Thất thoát quỹ | Cờ `claimed`; đặt `contributions` về 0 trước khi chuyển |
| Chủ dự án tự bơm vốn | Thao túng kết quả | Chặn ví chủ dự án góp vốn |
| Góp vốn sai thời điểm | Sai lệch kết quả | Kiểm tra `deadline` và `cancelled` |
| Thời hạn quá dài | Tiền bị giữ lâu | `MAX_DURATION` = 365 ngày |
| Người nhận là contract cần nhiều gas | Chuyển tiền thất bại | Dùng `.call` và kiểm tra kết quả |

## 6. Kiểm thử

- **Kiểm thử chức năng (Remix VM):** 29 kịch bản đạt, thực hiện trên phiên bản trước khi bổ sung `nonReentrant`, chặn tự góp và `MAX_DURATION`. Phạm vi gồm luồng thành công, thất bại, hủy, phân quyền và ràng buộc thời gian.
- **Kiểm thử bảo mật (Ganache, Shanghai):** 10 phép thử đạt trên phiên bản hiện tại.

| Tình huống tiêu biểu | Kết quả |
| --- | --- |
| Contract tấn công gọi lại `refund()` | Lời gọi lồng bị chặn |
| Ép 10 ETH vào contract | Không làm chiến dịch đạt mục tiêu |
| Người lạ gọi `withdraw()` | Bị từ chối |
| Chủ dự án tự góp vốn | Bị từ chối |
| Rút quỹ lần hai | Bị từ chối |
| Thời lượng vượt 365 ngày | Không triển khai được |

## 7. Hạn chế và hướng phát triển

**Hạn chế**

- Chủ dự án vẫn có thể dùng ví khác để tự góp vốn.
- ETH bị ép vào contract sẽ bị kẹt nếu chiến dịch thất bại hoặc bị hủy.
- Thời hạn phụ thuộc `block.timestamp`, có thể sai lệch nhỏ.
- Mỗi contract chỉ quản lý một chiến dịch.

**Hướng phát triển**

- Phân tích tĩnh bằng Slither và bổ sung bộ kiểm thử tự động.
- Triển khai lên testnet Sepolia và xác minh mã nguồn.
- Hỗ trợ nhiều chiến dịch và xây dựng giao diện web.
