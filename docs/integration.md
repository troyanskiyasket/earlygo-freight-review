# Integration proposal / Проект интеграции
A public partner API is not offered here. The proposed pilot would carry a shipment reference and confirmed facts from a transport management system to a licensed service. The service would return a review status and a possible discrepancy. The operator would confirm any action. Repeated delivery of the same job should incur no extra fee. Schema, availability, data location, limits and support require agreement.

Публичного партнёрского API здесь нет. Для пилота предлагаем передавать из транспортной системы условный номер рейса и подтверждённые факты. Сервис вернул бы статус проверки и возможную сумму расхождения. Дальнейшие действия подтверждает сотрудник. Повторная доставка того же задания не должна приводить к новому списанию. Состав полей, сроки, место обработки, лимиты и поддержка согласуются отдельно.

## Illustrative result / Условный ответ
```json
{"case":"sample-A","review":"check_amount","amount_to_review":9500,"currency":"RUB","action_sent":false}
```
This is an illustration only. В примере нет действующего адреса или формата подключения.

[Discuss a pilot / Обсудить пилот](https://early-go.ru/contacts)
