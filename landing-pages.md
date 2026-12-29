# Gộp lượt truy cập theo trang đích và giữ nguyên bộ lọc

Một trang sản phẩm có thể xuất hiện nhiều lần trong báo cáo do mỗi chiến dịch gắn một bộ tham số UTM. Nếu bỏ toàn bộ phần phía sau dấu hỏi, bạn dễ cộng nhầm cả lượt xem của những sản phẩm khác nhau.

Đoạn JavaScript này chỉ bỏ năm trường UTM thông dụng có tên trong danh sách. Các bộ lọc, thứ tự tham số và phần neo được giữ nguyên. Mỗi dòng dữ liệu đầu vào gồm một đường dẫn tương đối đã ẩn danh và số lượt truy cập nguyên không âm.

Trong ví dụ, hai dòng có id bằng 7 được gộp thành 5 lượt. Dòng có id bằng 8 vẫn tách riêng. Dòng bảng giá có 1 lượt. Tổng trước và sau đều là 11. Mở Node và chạy đoạn mã để kiểm lại.

```js
// Gom nhóm dòng báo cáo {path, visits} theo đường dẫn sau khi bỏ tham số tiếp thị.
// Ví dụ tính ngay trong bộ nhớ, không tải dữ liệu ra ngoài.

// Tham số tiếp thị cần loại, so khớp không phân biệt hoa thường.
const UTM = new Set(["utm_source", "utm_medium", "utm_campaign", "utm_content", "utm_term"]);

// Giới hạn an toàn của Number cho tổng lượt truy cập.
const MAX = Number.MAX_SAFE_INTEGER;

function stripUtm(path) {
  // Tách thủ công, không regex phức tạp, giữ nguyên đoạn #.
  const hash = path.indexOf("#");
  const body = hash === -1 ? path : path.slice(0, hash);
  const frag = hash === -1 ? "" : path.slice(hash);
  const q = body.indexOf("?");
  const base = q === -1 ? body : body.slice(0, q);
  const query = q === -1 ? "" : body.slice(q + 1);
  if (query === "") return base + frag;
  // Giữ thứ tự và giá trị lặp, chỉ loại đúng cặp utm_*.
  const kept = query.split("&").filter((pair) => {
    const key = pair.split("=")[0].toLowerCase();
    return !UTM.has(key);
  });
  if (kept.length === 0) return base + frag;
  return base + "?" + kept.join("&") + frag;
}

// Mỗi dòng có đường dẫn tương đối và số lượt truy cập.
// Kết quả giữ thứ tự xuất hiện đầu tiên của mỗi đường dẫn.
function groupLandingPages(rows) {
  if (!Array.isArray(rows)) throw new TypeError("rows phải là mảng");
  const counts = new Map();
  for (const row of rows) {
    if (row === null || typeof row !== "object") throw new TypeError("dòng phải là đối tượng");
    const { path, visits } = row;
    if (typeof path !== "string" || !path.trim() || path.trim() !== path) throw new TypeError("path phải là chuỗi khác rỗng");
    // Chỉ đếm các dòng đã được tách tên miền.
    if (/^[a-z][a-z0-9+.-]*:/i.test(path) || path.startsWith("//")) {
      throw new TypeError("path phải là đường dẫn tương đối");
    }
    if (!Number.isInteger(visits) || visits < 0) throw new TypeError("visits phải là số nguyên không âm");
    const key = stripUtm(path);
    const next = (counts.get(key) ?? 0) + visits;
    if (next > MAX) throw new RangeError("tràn số khi cộng lượt truy cập");
    counts.set(key, next);
  }
  return [...counts].map(([p, v]) => ({ path: p, visits: v }));
}

// Ví dụ với dữ liệu đã ẩn danh
{
  const rows = [
    { path: "/landing?utm_source=fb&id=7#top", visits: 3 },
    { path: "/landing?id=7&utm_source=FB#top", visits: 2 },
    { path: "/landing?id=8#top", visits: 5 },
    { path: "/pricing?utm_term=deal", visits: 1 },
  ];
  for (const r of groupLandingPages(rows)) console.log(JSON.stringify(r));
}
```

[aiseocore.com](https://aiseocore.com/)
