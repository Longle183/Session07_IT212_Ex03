# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Tái cấu trúc/Tối ưu mã nguồn cũ - Clean Code)

## 1. Phân tích các lỗi vi phạm Clean Code của mã nguồn ban đầu

Đoạn mã nguồn ban đầu tồn tại nhiều vấn đề nghiêm trọng về chất lượng và khả năng bảo trì:

### 1.1. Đặt tên biến không có ý nghĩa

Các biến:

```java
f
out
r
l
t
p
w
```

quá ngắn và không phản ánh mục đích sử dụng.

Ví dụ:

```java
double t = 0;
```

Người đọc không biết `t` là tổng tiền đơn hàng hay dữ liệu gì khác.

---

### 1.2. Vi phạm SRP (Single Responsibility Principle)

Phương thức:

```java
gen(...)
```

đồng thời thực hiện:

* Đọc file.
* Parse dữ liệu.
* Tính tổng doanh thu.
* Lọc đơn hàng.
* Ghi file báo cáo.
* In log.

Một phương thức đảm nhiệm quá nhiều trách nhiệm.

---

### 1.3. Thiếu xử lý ngoại lệ an toàn

Các lỗi sau có thể làm chương trình sập:

```java
IOException
NumberFormatException
ArrayIndexOutOfBoundsException
```

Chỉ cần một dòng dữ liệu lỗi là toàn bộ tiến trình dừng lại.

---

### 1.4. Hardcode logic trong mã nguồn

```java
p[2].equals("COMPLETED")
```

```java
amt > 100
```

Các giá trị nghiệp vụ bị gắn cứng trong code.

---

### 1.5. Không sử dụng Logging Framework

```java
System.out.println(...)
```

không phù hợp môi trường doanh nghiệp.

Khó:

* Theo dõi log.
* Phân tích lỗi.
* Giám sát hệ thống.

---

### 1.6. Không sử dụng try-with-resources

Tài nguyên file được đóng thủ công:

```java
r.close();
w.close();
```

Nếu phát sinh exception trước đó có thể gây rò rỉ tài nguyên.

---

# 2. Chuỗi Prompt Cải tiến (Refinement Chain)

## Vòng 1 - Robustness

### Prompt

```text
Bạn là Java Senior Developer.

Hãy refactor đoạn code ReportGenerator sau theo hướng tăng độ ổn định (Robustness).

Yêu cầu:

1. Kiểm tra tham số đầu vào:
   - inputFilePath không được null hoặc rỗng.
   - outputFilePath không được null hoặc rỗng.

2. Xử lý IOException an toàn.

3. Xử lý NumberFormatException:
   - Nếu một dòng dữ liệu chứa amount không hợp lệ thì bỏ qua dòng đó.
   - Không làm dừng toàn bộ quá trình xử lý.

4. Nếu dòng dữ liệu không đủ số cột thì bỏ qua.

5. Sử dụng try-with-resources.

6. Giữ nguyên nghiệp vụ hiện tại.

Trả về mã nguồn Java hoàn chỉnh.
```

---

## Vòng 2 - Clean Code & SRP

### Prompt

```text
Tiếp tục cải tiến mã nguồn đã refactor ở vòng trước.

Yêu cầu:

1. Áp dụng nguyên tắc Single Responsibility Principle (SRP).

2. Tách riêng:
   - Đọc file.
   - Xử lý dữ liệu.
   - Ghi báo cáo.

3. Đổi toàn bộ tên biến sang tên có ý nghĩa theo quy ước camelCase.

4. Tạo các class hoặc method riêng biệt cho từng nhiệm vụ.

5. Giữ nguyên logic nghiệp vụ:
   - Chỉ lấy đơn hàng COMPLETED.
   - amount > 100.

6. Trình bày mã nguồn sạch theo chuẩn Clean Code.
```

---

## Vòng 3 - Logging & Context Tuning

### Prompt

```text
Tiếp tục cải tiến mã nguồn ở vòng 2.

Yêu cầu:

1. Tích hợp Lombok và @Slf4j.

2. Thay toàn bộ System.out.println bằng log.info() hoặc log.error().

3. Trích xuất các giá trị hardcode:
   - COMPLETED
   - 100

   thành hằng số hoặc tham số cấu hình.

4. Ghi log:
   - Bắt đầu xử lý file.
   - Số lượng đơn hợp lệ.
   - Tổng doanh thu.
   - Các dòng lỗi bị bỏ qua.
   - Kết thúc xử lý.

5. Trả về phiên bản production-ready.
```

---

# 3. Mã nguồn Java hoàn chỉnh sau tối ưu

## ReportData.java

```java
import java.util.List;

public class ReportData {

    private final double totalAmount;
    private final List<String> completedOrderIds;

    public ReportData(
            double totalAmount,
            List<String> completedOrderIds) {

        this.totalAmount = totalAmount;
        this.completedOrderIds = completedOrderIds;
    }

    public double getTotalAmount() {
        return totalAmount;
    }

    public List<String> getCompletedOrderIds() {
        return completedOrderIds;
    }
}
```

---

## ReportFileReader.java

```java
import lombok.extern.slf4j.Slf4j;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;

@Slf4j
public class ReportFileReader {

    public List<String> readLines(String inputFilePath)
            throws IOException {

        return Files.readAllLines(
                Path.of(inputFilePath)
        );
    }
}
```

---

## ReportProcessor.java

```java
import lombok.extern.slf4j.Slf4j;

import java.util.ArrayList;
import java.util.List;

@Slf4j
public class ReportProcessor {

    public static final String COMPLETED_STATUS =
            "COMPLETED";

    public static final double MIN_AMOUNT =
            100.0;

    public ReportData process(
            List<String> lines) {

        double totalAmount = 0;

        List<String> completedOrderIds =
                new ArrayList<>();

        for (String line : lines) {

            try {

                String[] columns =
                        line.split(",");

                if (columns.length < 3) {

                    log.warn(
                            "Skipping invalid row: {}",
                            line
                    );

                    continue;
                }

                String orderId =
                        columns[0];

                double amount =
                        Double.parseDouble(
                                columns[1]
                        );

                String status =
                        columns[2];

                if (COMPLETED_STATUS.equals(status)
                        && amount > MIN_AMOUNT) {

                    totalAmount += amount;

                    completedOrderIds.add(
                            orderId
                    );
                }

            } catch (
                    NumberFormatException ex) {

                log.error(
                        "Invalid amount in row: {}",
                        line
                );
            }
        }

        return new ReportData(
                totalAmount,
                completedOrderIds
        );
    }
}
```

---

## ReportWriter.java

```java
import java.io.IOException;
import java.io.PrintWriter;
import java.nio.file.Files;
import java.nio.file.Path;

public class ReportWriter {

    public void writeReport(
            String outputFilePath,
            ReportData reportData)
            throws IOException {

        try (PrintWriter writer =
                     new PrintWriter(
                             Files.newBufferedWriter(
                                     Path.of(
                                             outputFilePath
                                     )
                             ))) {

            writer.println(
                    "Total: "
                            + reportData.getTotalAmount()
            );

            for (String orderId :
                    reportData.getCompletedOrderIds()) {

                writer.println(
                        "Order ID: "
                                + orderId
                );
            }
        }
    }
}
```

---

## ReportGenerator.java

```java
import lombok.extern.slf4j.Slf4j;

import java.io.IOException;
import java.util.List;

@Slf4j
public class ReportGenerator {

    private final ReportFileReader fileReader =
            new ReportFileReader();

    private final ReportProcessor processor =
            new ReportProcessor();

    private final ReportWriter writer =
            new ReportWriter();

    public void generateReport(
            String inputFilePath,
            String outputFilePath)
            throws IOException {

        if (inputFilePath == null
                || inputFilePath.isBlank()) {

            throw new IllegalArgumentException(
                    "Input file path is required"
            );
        }

        if (outputFilePath == null
                || outputFilePath.isBlank()) {

            throw new IllegalArgumentException(
                    "Output file path is required"
            );
        }

        log.info(
                "Start processing file: {}",
                inputFilePath
        );

        List<String> lines =
                fileReader.readLines(
                        inputFilePath
                );

        ReportData reportData =
                processor.process(lines);

        writer.writeReport(
                outputFilePath,
                reportData
        );

        log.info(
                "Completed orders: {}",
                reportData.getCompletedOrderIds()
                        .size()
        );

        log.info(
                "Total amount: {}",
                reportData.getTotalAmount()
        );

        log.info(
                "Report generated successfully: {}",
                outputFilePath
        );
    }
}
```

---

# Kết quả đạt được sau 3 vòng cải tiến

* Kiểm tra dữ liệu đầu vào đầy đủ.
* Không làm sập chương trình khi gặp dữ liệu lỗi.
* Áp dụng SRP đúng chuẩn.
* Đặt tên biến rõ nghĩa.
* Sử dụng try-with-resources.
* Tích hợp Lombok + @Slf4j.
* Loại bỏ System.out.println.
* Loại bỏ hardcode nghiệp vụ.
* Mã nguồn dễ bảo trì, dễ mở rộng và phù hợp môi trường doanh nghiệp.
