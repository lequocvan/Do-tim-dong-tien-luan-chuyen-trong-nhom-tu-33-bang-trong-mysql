# Do-tim-dong-tien-luan-chuyen-trong-nhom-tu-36-bang-trong-mysql
Câu lệnh nào có thể: Dò tìm dòng tiền luân chuyển lòng vòng trong nhóm từ 36 bảng dữ liệu (ctr, dwt, eft) có cấu trúc giống nhau giữa 36 bảng dữ liệu gồm có: 
"sogt" ; "tenkh" ; "thoidiem" ; "loaigd" ; "loaitien" ; "sotien" ; "quydoi" ; "kieukh" ; 
"ngaysinh" ; "noioht" ; "quoctich" ; "diachitt"  ; "lydomucdich" ; "macn" ; "magd" 

Vì là dữ liệu nội bộ nên không thể cung cấp, tôi đã hỏi Free Google Gemini về cách thức phương pháp và câu lệnh truy vấn vẫn chưa ổn định có kết quả khả quan!
Bước 01: 
-- Bước 1: Tạo VIEW để tổng hợp dữ liệu giao dịch từ 33 bảng (11 tháng * 3 loại)
CREATE VIEW view_giao_dich_tong_hop AS
SELECT
    'CTR' AS loai_bang,
    sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem
FROM ctr_202501
UNION ALL
SELECT 'CTR', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM ctr_202502
UNION ALL
SELECT 'CTR', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM ctr_202503
UNION ALL
SELECT 'CTR', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM ctr_202504
UNION ALL
SELECT 'CTR', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM ctr_202505
UNION ALL
SELECT 'CTR', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM ctr_202506
UNION ALL
SELECT 'CTR', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM ctr_202507
UNION ALL
SELECT 'CTR', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM ctr_202508
UNION ALL
SELECT 'CTR', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM ctr_202509
UNION ALL
SELECT 'CTR', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM ctr_202510
UNION ALL
SELECT 'CTR', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM ctr_202511
UNION ALL
SELECT 'CTR', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM ctr_202511

UNION ALL

SELECT 'DWT', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM dwt_202501
UNION ALL
SELECT 'DWT', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM dwt_202502
UNION ALL
SELECT 'DWT', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM dwt_202503
UNION ALL
SELECT 'DWT', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM dwt_202504
UNION ALL
SELECT 'DWT', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM dwt_202505
UNION ALL
SELECT 'DWT', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM dwt_202506
UNION ALL
SELECT 'DWT', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM dwt_202507
UNION ALL
SELECT 'DWT', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM dwt_202508
UNION ALL
SELECT 'DWT', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM dwt_202509
UNION ALL
SELECT 'DWT', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM dwt_202510
UNION ALL
SELECT 'DWT', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM dwt_202511
UNION ALL
SELECT 'DWT', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM dwt_202512

UNION ALL

SELECT 'EFT', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM eft_202501
UNION ALL
SELECT 'EFT', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM eft_202502
UNION ALL
SELECT 'EFT', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM eft_202503
UNION ALL
SELECT 'EFT', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM eft_202504
UNION ALL
SELECT 'EFT', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM eft_202505
UNION ALL
SELECT 'EFT', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM eft_202506
UNION ALL
SELECT 'EFT', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM eft_202507
UNION ALL
SELECT 'EFT', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM eft_202508
UNION ALL
SELECT 'EFT', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM eft_202509
UNION ALL
SELECT 'EFT', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM eft_202510
UNION ALL
SELECT 'EFT', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM eft_202511
UNION ALL
SELECT 'EFT', sogt, tenkh, kieukh, ngaysinh, quoctich, diachitt,  loaigd, loaitien, magd, sotien, quydoi, lydomucdich, macn, thoidiem FROM eft_202512
;

Bước 02: đây là bước đã điều chỉnh tham số theo đề xuất của Gemini nhưng không trả ra kết quả hợp lý
Bước 02: 
-- LỆNH PHÂN TÍCH THEO NHÓM SOGT VÀ MACN cùng một khách hàng và cùng một chi nhánh
WITH ChuanBiDuLieu_SOGT_MACN AS (
    -- Bước 1: Áp dụng hàm cửa sổ LEAD() để lấy thông tin giao dịch liền kề tiếp theo
    SELECT
        *,
        -- *** THAM SỐ ĐÃ ĐƯỢC CẬP NHẬT ***
        -- Dùng PARTITION BY sogt và macn để so sánh các giao dịch của cùng một khách hàng tại cùng một chi nhánh
        LEAD(loaigd, 1) OVER (PARTITION BY sogt, macn ORDER BY thoidiem) AS next_loaigd,
        LEAD(quydoi, 1) OVER (PARTITION BY sogt, macn ORDER BY thoidiem) AS next_quydoi,
        LEAD(thoidiem, 1) OVER (PARTITION BY sogt, macn ORDER BY thoidiem) AS next_thoidiem
    FROM view_giao_dich_tong_hop
    WHERE loaigd LIKE 'D%' OR loaigd LIKE 'O%' OR loaigd LIKE 'C%' OR loaigd LIKE 'I%'
),
PhanTichRoundTrip AS (
    -- Bước 2: Định danh dấu hiệu Round-Tripping (RT)
    SELECT
        *,
        CASE
            -- Mẫu hình 1: Tiền Đi -> Tiền Về (OUT -> IN)
            WHEN
                (loaigd LIKE 'D%' OR loaigd LIKE 'O%')
                AND (next_loaigd LIKE 'C%' OR next_loaigd LIKE 'I%')
                AND ABS(quydoi - next_quydoi) / quydoi < 0.02                       -- Cập nhật: Độ lệch 2%
                AND TIMESTAMPDIFF(HOUR, thoidiem, next_thoidiem) <= 12              -- Cập nhật: Thời gian 12 giờ
            THEN 'RT_DI_VE_SOGT_MACN'

            -- Mẫu hình 2: Tiền Về -> Tiền Đi (IN -> OUT)
            WHEN
                (loaigd LIKE 'C%' OR loaigd LIKE 'I%')
                AND (next_loaigd LIKE 'D%' OR next_loaigd LIKE 'O%')
                AND ABS(quydoi - next_quydoi) / quydoi < 0.02                       -- Cập nhật: Độ lệch 2%
                AND TIMESTAMPDIFF(HOUR, thoidiem, next_thoidiem) <= 12              -- Cập nhật: Thời gian 12 giờ
            THEN 'RT_VE_DI_SOGT_MACN'
            
            ELSE 'GD_THUONG'
        END AS ket_qua_dinh_danh_rt
    FROM ChuanBiDuLieu_SOGT_MACN
)
-- Bước 3: Lọc kết quả cuối cùng dựa trên cột đã tạo
SELECT
    loai_bang,
    sogt,
    tenkh,
    macn, -- Thêm macn vào kết quả để dễ dàng phân tích
    thoidiem,
    loaigd,
    sotien,
    quydoi,
    next_loaigd,
    next_quydoi,
    next_thoidiem,
    ket_qua_dinh_danh_rt
FROM
    PhanTichRoundTrip
WHERE
    ket_qua_dinh_danh_rt <> 'GD_THUONG'
ORDER BY
    sogt, macn, thoidiem;
