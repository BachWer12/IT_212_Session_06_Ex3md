# Bài 3: Thực hành Refactor & Nâng cấp Giao dịch (Refinement Process - Robustness & Logging)

## 1. Phân tích các lỗ hổng nghiêm trọng của đoạn code thô ban đầu

```java
public class OrderPlacementService {
    private InventoryRepository inventoryRepository;
    private PaymentGateway paymentGateway;
    private OrderRepository orderRepository;
    public void placeOrder(Order order) {
        // Trừ kho
        for (OrderItem item : order.getItems()) {
            Product product = inventoryRepository.findById(item.getProductId()).orElse(null);
            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
        }
        // Thanh toán qua Gateway
        paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
        // Lưu đơn hàng
        orderRepository.save(order);
    }
}
```

**Vấn đề:**
1. **Không kiểm tra null** trên `product` có thể null → NPE.
2. **Không kiểm tra tồn kho đủ** → có thể âm.
3. **Không xử lý lỗi thanh toán** → nếu thanh toán thất bại, kho đã bị trừ không rollback.
4. **Không có transaction** → không atomic.
5. **Không log** → khó debug.
6. **Không có xử lý ngoại lệ** cụ thể.

## 2. Ba vòng Prompt Cải tiến (Refinement Chain)

### Vòng 1 – Robustness
```
Bạn là một Java Engineer có kinh nghiệm về độ bền và xử lý lỗi.
Hãy refactor đoạn code sau để:
1. Kiểm tra null và rỗng đối với order và các mục.
2. Kiểm tra tồn kho trước khi trừ; nếu không đủ hoặc sản phẩm không tồn tại, ném OutOfStockException.
3. Bắt các ngoại lệ từ paymentGateway.charge và bao béch vào PaymentFailedException.
4. Giữ cấu trúc lớp và tên phương thức như cũ.
```

### Vòng 2 – Maintainability & Clean Code
```
Bạn là một Senior Engineer quan tâm đến Clean Code và quản lý giao dịch.
Trong kết quả từ vòng 1, hãy thêm:
1. Annotation @Transactional (Spring) trên phương thức placeOrder để đảm bảo ACID.
2. Sử dụng Lombok: @RequiredArgsConstructor để tạo constructor, @Slf4j để logging.
3. Ghi log ở mức INFO cho mỗi bước chính (bắt đầu, kiểm tra kho, trừ kho, gọi thanh toán, lưu đơn) và mức ERROR khi có ngoại lệ.
4. Đảm bảo mã sạch, không lặp, và có tính đọc dễ.
```

### Vòng 3 – Context‑specific Tuning
```
Bạn là một Architect chịu trách nhiệm về tính tin cậy và khả năng kiểm thử.
Ở kết quả từ vòng 2, hãy:
1. Thay đổi trả về từ void thành OrderPlacementResult (contains orderId, success flag, message).
2. Viết lớp JUnit test sử dụng Mockito để mock InventoryRepository, PaymentGateway, OrderRepository.
3. Test trường hợp thanh toán thất bại: xác nhận PaymentFailedException được ném và kho được rollback (verify rằng không có lưu thay đổi trên inventoryRepository).
4. Đảm bảo lớp test được annotate với @ExtendWith(MockitoExtension.class).
```

## 3. Minh chứng chạy thực tế (kết quả AI sau 3 vòng)

### OrderPlacementResult.java
```java
package com.example.order;

public class OrderPlacementResult {
    private final Long orderId;
    private final boolean success;
    private final String message;

    public OrderPlacementResult(Long orderId, boolean success, String message) {
        this.orderId = orderId;
        this.success = success;
        this.message = message;
    }

    public Long getOrderId() { return orderId; }
    public boolean isSuccess() { return success; }
    public String getMessage() { return message; }
}
```

### OutOfStockException.java
```java
package com.example.order;

public class OutOfStockException extends RuntimeException {
    public OutOfStockException(String message) {
        super(message);
    }
}
```

### PaymentFailedException.java
```java
package com.example.order;

public class PaymentFailedException extends RuntimeException {
    public PaymentFailedException(String message) {
        super(message);
    }
}
```

### OrderPlacementService.java (sau 3 vòng)
```java
package com.example.order;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.Objects;

@RequiredArgsConstructor
@Service
@Slf4j
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    @Transactional
    public OrderPlacementResult placeOrder(Order order) {
        Objects.requireNonNull(order, "Order must not be null");
        if (order.getItems() == null || order.getItems().isEmpty()) {
            throw new IllegalArgumentException("Order must contain at least one item");
        }

        log.info("Bắt đầu xử lý đơn hàng {} cho khách hàng {}", order.getId(), order.getCustomerId());

        // 1. Kiểm tra và trừ kho
        for (OrderItem item : order.getItems()) {
            Long productId = item.getProductId();
            Integer quantity = item.getQuantity();

            Product product = inventoryRepository.findById(productId)
                    .orElseThrow(() -> new OutOfStockException(
                            "Product with id " + productId + " not found"));

            int available = product.getStock();
            if (available < quantity) {
                throw new OutOfStockException(
                        "Insufficient stock for product " + productId +
                                ". Available: " + available + ", requested: " + quantity);
            }

            product.setStock(available - quantity);
            inventoryRepository.save(product);
            log.info("Đã trừ {} unités của sản phẩm {} (còn lại {})", quantity, productId, product.getStock());
        }

        // 2. Thanh toán qua gateway
        try {
            log.info("Thực hiện thanh toán {} VND cho khách hàng {}", order.getTotalAmount(), order.getCustomerId());
            paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
            log.info("Thanh toán thành công");
        } catch (Exception ex) {
            log.error("Thanh toán thất bại: {}", ex.getMessage(), ex);
            throw new PaymentFailedException("Payment failed: " + ex.getMessage());
        }

        // 3. Lưu đơn hàng
        Order savedOrder = orderRepository.save(order);
        log.info("Đơn hàng đã được lưu với id {}", savedOrder.getId());

        return new OrderPlacementResult(savedOrder.getId(), true, "Order placed successfully");
    }
}
```

### OrderPlacementServiceTest.java
```java
package com.example.order;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

@ExtendWith(MockitoExtension.class)
class OrderPlacementServiceTest {

    @Mock
    private InventoryRepository inventoryRepository;

    @Mock
    private PaymentGateway paymentGateway;

    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderPlacementService service;

    private Order order;
    private OrderItem item;
    private Product product;

    @BeforeEach
    void setUp() {
        product = new Product();
        product.setId(1L);
        product.setStock(100);

        item = new OrderItem();
        item.setProductId(1L);
        item.setQuantity(2);

        order = new Order();
        order.setId(100L);
        order.setCustomerId(200L);
        order.setItems(java.util.List.of(item));
        order.setTotalAmount(new java.math.BigDecimal("50000"));
    }

    @Test
    void shouldPlaceOrderSuccessfully() {
        when(inventoryRepository.findById(1L)).thenReturn(java.util.Optional.of(product));
        when(paymentGateway.charge(200L, new java.math.BigDecimal("50000"))).thenReturn(void.class);
        when(orderRepository.save(order)).thenReturn(order);

        OrderPlacementResult result = service.placeOrder(order);

        assertTrue(result.isSuccess());
        assertEquals(100L, result.getOrderId());
        verify(inventoryRepository, times(1)).save(product);
        verify(orderRepository, times(1)).save(order);
    }

    @Test
    void shouldThrowPaymentFailedException_whenPaymentFails() {
        when(inventoryRepository.findById(1L)).thenReturn(java.util.Optional.of(product));
        doThrow(new RuntimeException("Network error")).when(paymentGateway).charge(200L, new java.math.BigDecimal("50000"));

        assertThrows(PaymentFailedException.class, () -> service.placeOrder(order));

        // Kiểm tra rollback: inventory không được lưu
        verify(inventoryRepository, never()).save(any());
        verify(orderRepository, never()).save(any());
    }

    @Test
    void shouldThrowOutOfStockException_whenInsufficientStock() {
        product.setStock(1); // chỉ còn 1
        when(inventoryRepository.findById(1L)).thenReturn(java.util.Optional.of(product));

        assertThrows(OutOfStockException.class, () -> service.placeOrder(order));
    }
}
```