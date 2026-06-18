[Вернуться](../../00-context/overview.md)

```mermaid
gantt
title Временная диаграмма SLA по сквозному процессу ABM
dateFormat  YYYY-MM-DD
axisFormat  %d.%m

%% Предположим старт сегодня; при необходимости поменяй дату START
%% Можно также заменить относительными "after <task-id>" без дат.

section Pre-sales
Импорт/очистка данных (≤1д + ≤2д)      :         ps_clean, 2025-01-01, 3d
Определение ICP (≤3д)                   :         ps_icp,   after ps_clean, 3d
Верификация контактов (≤2д)             :         ps_verify,after ps_icp,   2d
Передача A/B лидов в CRM (≤1д)          :         ps_handover,after ps_verify,1d

section Sales (квалификация)
Первичный контакт + BANT (≤3д)          :         s_bant,   after ps_handover,3d
Решение - Qualified / Nurturing (≤1д)    :         s_decide, after s_bant,   1d
Создание сделки (≤1д)                    :         s_deal,   after s_decide,1d

section Nurturing (если отложено)
Статус Nurturing + follow-up (30–90д)   :         n_nurt,   after s_decide,30d
Реактивация + реквалификация (≤2д)      :         n_react,  after n_nurt,  2d

section Account & Traffic (медиаплан)
Сбор/уточнение брифа (≤3д)              :         a_brief,  after s_deal,  3d
Draft медиаплана (≤5д)                   :         a_plan,   after a_brief, 5d
Расчёты по каналам (≤3д)                 :         t_calc,   after a_plan,  3d
Валидация и финализация (≤2д)            :         a_validate,after t_calc, 2d
Передача Sales для защиты (≤1д)          :         a_to_sales,after a_validate,1d

section Sales (презентация)
Презентация и согласование (≤5д)        :         s_present,after a_to_sales,5d
Подготовка КП (≤1д)                      :         s_cp,     after s_present,1d

section Договор (Документооборот + Юр.)
Проект договора (≤2д)                    :         d_draft,  after s_cp,    2d
Юр. проверка (≤2д)                        :         l_check,  after d_draft, 2d
Подписание (≤3д)                          :         d_sign,   after l_check, 3d
Регистрация рекламы через ОРД→ЕРИР (≤1д) :         l_erir,   after d_sign,  1d

section Запуск и исполнение
Технический запуск (≤2д)                 :         t_launch, after l_erir,  2d
Мониторинг/оптимизация (еженед.)         :         run_week, after t_launch,14d

section Отчётность и ОКК
Финальный отчёт (≤5д)                    :         rep_final,after run_week,5d
ОКК-аудит по кампании                    :         q_qa,     after rep_final,3d
```