# C_cnpm_documents
Đích native/dự kiến: ir.attachment; app Documents nếu có hoặc erp.document.folder/version mới. Dependencies public: base, mail.

documents không có trong kho public đã kiểm tra. Không coi access_token/public attachment là ACL nội bộ; chốt storage, phiên bản và retention trước code.

Hai task: DOC-AI-01 Phân loại tài liệu và đề xuất vị trí trong cây thư mục; DOC-AI-02 Trích metadata có schema theo loại tài liệu. Mỗi task phải có phần học, checkpoint, baseline, ablation và đánh giá riêng; source vendor không cho phép gọi API cloud.

Tài liệu chưa phải add-on đã cài. Trước code phải chốt edition/models/field/state/XML ID thực tế; Leader duyệt kế hoạch và chỉ Leader merge repo gốc.
