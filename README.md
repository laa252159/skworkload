# skworkload

Статическая страница для отображения текущей нагрузки и истории (за последний час) сервера DEVHOME.

- CPU (%)
- Память (%)
- Сеть (RX/TX)

Данные берёт из `https://metrics.starkuz.ru/api/metrics` (Prometheus + node-exporter на DEVHOME).

Публикация на сайте: используется как источник для `https://skworkload.starkuz.ru/` (развёртывание через devhome-gitops/k8s).
