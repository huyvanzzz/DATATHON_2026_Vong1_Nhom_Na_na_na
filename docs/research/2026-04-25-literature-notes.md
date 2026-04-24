# Datathon 2026 Literature Notes

**Purpose:** Ghi lại nguồn nghiên cứu và thực hành tốt dùng để thiết kế plan EDA, forecasting, report. Các nguồn này chỉ dùng để định hướng phương pháp và trích dẫn trong report. Không dùng dữ liệu ngoài làm feature cho mô hình vì đề cấm.

## Source Map

| Chủ đề | Nguồn | Điểm dùng trong bài |
|---|---|---|
| Retail demand forecasting | Haque, Amin, Miah, "Retail Demand Forecasting: A Comparative Study for Multivariate Time Series", arXiv 2023, https://arxiv.org/abs/2308.11939 | Forecast bán lẻ nên xem doanh thu là bài toán chuỗi thời gian đa biến; với ràng buộc đề, biến "ngoại sinh" phải lấy từ dữ liệu nội bộ như promotion, traffic, inventory, returns, calendar-derived features. |
| Retail forecasting competition | Makridakis, Spiliotis, Assimakopoulos, "The M5 Accuracy competition", PDF, https://statmodeling.stat.columbia.edu/wp-content/uploads/2021/10/M5_accuracy_competition.pdf | Hỗ trợ hướng dùng calendar/price/event-like features, lag features, grouped/correlated retail signals, và backtesting có kiểm soát. |
| E-commerce sales forecasting | Bandara et al., "Sales Demand Forecast in E-commerce using a Long Short-Term Memory Neural Network Methodology", arXiv 2019, https://arxiv.org/abs/1901.04028 | Gợi ý khai thác thông tin cross-series trong e-commerce. Trong bài này nên ưu tiên model tabular/time-series đơn giản trước; deep learning chỉ là stretch goal nếu còn thời gian. |
| Time-series validation | scikit-learn `TimeSeriesSplit`, https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.TimeSeriesSplit.html | Dùng expanding-window CV để tránh train trên tương lai và test trên quá khứ. Có thể dùng `gap` khi feature lag/rolling có nguy cơ leakage. |
| Explainability | "Explaining ML predictions with SHAP", SciPy Proceedings, https://proceedings.scipy.org/articles/mhum9729 | Dùng Tree SHAP hoặc permutation importance để giải thích feature drivers bằng ngôn ngữ kinh doanh. |
| Customer segmentation | "Analysis for Customer Lifetime Value Categorization with RFM Model", Procedia Computer Science 2019, https://www.sciencedirect.com/science/article/pii/S1877050919319015 | Dùng RFM/CLV proxy để phân nhóm khách hàng thành nhóm giá trị cao, thường, dormant; nối sang recommendation CRM. |
| CLTV in fashion e-commerce | Chamberlain et al., "Customer Lifetime Value Prediction Using Embeddings", arXiv 2017, https://arxiv.org/abs/1703.02596 | CLTV giúp phân bổ marketing spend, nuôi dưỡng khách hàng giá trị cao, và giảm exposure tới nhóm lỗ. |
| Promotion profitability | Li, Yada, Zennyo, "Duration of price promotion and product profit", Journal of Retailing and Consumer Services 2021, https://www.sciencedirect.com/science/article/abs/pii/S0969698920312856 | Đánh giá promo không chỉ bằng doanh thu; phải xét margin, return/refund, duration, và hiệu ứng giảm dần. |
| Online fashion returns | "New insights in online fashion retail returns", Journal of Business Economics, https://link.springer.com/article/10.1007/s11573-021-01032-1 | Fashion e-commerce có uncertainty về fit/touch, làm returns cao; nên phân tích `wrong_size`, review rating, delivery delay, category/size. |
| Size and fit returns | Nestler et al., "SizeFlags: Reducing Size and Fit Related Returns in Fashion E-Commerce", arXiv 2021, https://arxiv.org/abs/2106.03532 | Wrong size/fit là driver quan trọng của return và ảnh hưởng profitability, customer experience, môi trường. |
| Reverse logistics | Marriott et al., "The billion-pound question in fashion E-commerce", Transportation Research Part E 2025, https://www.sciencedirect.com/science/article/pii/S1366554524004952 | Returns tạo chi phí reverse logistics lớn; insight vận hành nên nối return với SKU/category/region/delivery. |
| Traffic to conversion | Muralidhar, Lakkanna, "From Clicks to Conversions", arXiv 2024, https://arxiv.org/abs/2403.16115 | Traffic source có hiệu quả chuyển đổi khác nhau; nên phân tích sessions, bounce, duration, lag với revenue. |
| Data storytelling | Schröder et al., "Telling stories with data - A systematic review", arXiv 2023, https://arxiv.org/abs/2312.01164 | Report nên dùng narrative structure để biến chart thành quyết định, không liệt kê hình rời rạc. |

## Method Constraints For This Competition

- Không dùng nguồn ngoài để tạo feature cho forecast. Ví dụ: không thêm ngày lễ Việt Nam từ web nếu file dữ liệu không có.
- Có thể trích dẫn paper/blog trong report để giải thích lý do chọn phương pháp.
- Với forecasting, chỉ dùng `data/sales.csv` cho target lịch sử và các file nội bộ khác nếu dữ liệu đó thật sự có sẵn tại thời điểm dự báo.
- `data/sample_submission.csv` chỉ dùng để lấy format và thứ tự ngày. Không dùng các giá trị Revenue/COGS trong file này để train hoặc tune.

## Research Implications For The Plan

1. EDA phải vượt mô tả: mỗi insight cần có descriptive, diagnostic, predictive, prescriptive.
2. Promotion phải đo cả uplift và trade-off: revenue, discount rate, gross margin, refund/return.
3. Customer segmentation nên dùng RFM/CLV proxy trước, clustering chỉ là tùy chọn nếu có thời gian.
4. Operations analysis nên nối stockout/fill rate/delay/rating/returns để tạo insight prescriptive.
5. Traffic analysis nên đo chất lượng traffic, không chỉ volume.
6. Forecasting nên đi từ baseline có kiểm soát đến model ML, mọi cải tiến phải được đo bằng backtest thời gian.
7. Explainability là yêu cầu chấm điểm, không phải phần trang trí.
