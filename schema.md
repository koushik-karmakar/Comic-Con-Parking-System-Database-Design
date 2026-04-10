## Eraser Diagram Code
```
vehicles [icon: truck, color: blue] {
  id                int         pk
  license_plate     varchar(20) unique
  category_id       int         fk
  owner_name        varchar(50)
  owner_contact     varchar(15)
  is_ev             boolean
  is_active         boolean
  notes             varchar(300)
  registered_at     timestamp
}

vehicle_categories [icon: car, color: blue] {
  id                int         pk
  category_name     varchar(50)
  description       varchar(300)
  hourly_rate       decimal(10,2)
  max_hours         int
  created_at        timestamp
}

access_categories [icon: tag, color: purple] {
  id                int         pk
  access_name       varchar(50)
  description       varchar(300)
  priority_level    int
  created_at        timestamp
}

vehicle_access [icon: link, color: purple] {
  id                int         pk
  vehicle_id        int         fk
  access_id         int         fk
  pass_number       varchar(50) unique
  is_active         boolean
  granted_at        timestamp
  valid_until       timestamp
  granted_by        varchar(100)
}

parking_zones [icon: map, color: green] {
  id                int         pk
  zone_name         varchar(10)
  floor_level       int
  floor_label       varchar(20)
  total_capacity    int
  available_capacity int
  is_active         boolean
  description       varchar(300)
  created_at        timestamp
}

spot_categories [icon: bookmark, color: orange] {
  id                int         pk
  category_name     varchar(50)
  is_reserved       boolean
  description       varchar(300)
  created_at        timestamp
}

parking_spots [icon: parking, color: green] {
  id                int         pk
  zone_id           int         fk
  spot_category_id  int         fk
  spot_code         varchar(10) unique
  floor_level       int
  is_wide_bay       boolean
  has_ev_charger    boolean
  is_available      boolean
  is_active         boolean
  last_serviced_at  timestamp
  created_at        timestamp
}

spot_access_requirements [icon: shield, color: orange] {
  id                int         pk
  spot_category_id  int         fk
  access_id         int         fk
}

parking_tickets [icon: file-text, color: yellow] {
  id                int         pk
  ticket_number     varchar(20) unique
  session_id        int         fk
  issued_at         timestamp
  issued_by         varchar(100)
  status            enum(active, closed, cancelled)
}

parking_sessions [icon: clock, color: yellow] {
  id                int         pk
  vehicle_id        int         fk
  spot_id           int         fk
  ticket_id         int         fk unique
  operator_id       int         fk
  entry_time        timestamp
  exit_time         timestamp
  duration_minutes  int
  gate_entry        varchar(20)
  gate_exit         varchar(20)
  notes             varchar(300)
  status            enum(active, completed, overstay)
  created_at        timestamp
}

payment_records [icon: credit-card, color: red] {
  id                int         pk
  session_id        int         fk unique
  amount_due        decimal(10,2)
  discount_amount   decimal(10,2)
  amount_paid       decimal(10,2)
  payment_method    enum(upi, cash, card, wallet, free)
  status            enum(pending, paid, waived, failed)
  invoice_number    varchar(50) unique
  transaction_ref   varchar(100)
  paid_at           timestamp
  processed_by      varchar(100)
  created_at        timestamp
}

spot_availability_log [icon: activity, color: gray] {
  id                int         pk
  spot_id           int         fk
  session_id        int         fk
  changed_to        enum(occupied, available)
  reason            varchar(300)
  changed_by        varchar(100)
  changed_at        timestamp
}

staff [icon: user, color: gray] {
  id                int         pk
  full_name         varchar(100)
  role              enum(gate_operator, cashier, supervisor, admin)
  contact           varchar(15)
  zone_id           int         fk
  is_active         boolean
  joined_at         timestamp
}

vehicles.category_id                      > vehicle_categories.id
vehicle_access.vehicle_id                 > vehicles.id
vehicle_access.access_id                  > access_categories.id
parking_spots.zone_id                     > parking_zones.id
parking_spots.spot_category_id            > spot_categories.id
spot_access_requirements.spot_category_id > spot_categories.id
spot_access_requirements.access_id        > access_categories.id
parking_sessions.vehicle_id              > vehicles.id
parking_sessions.spot_id                 > parking_spots.id
parking_sessions.ticket_id               - parking_tickets.id
parking_sessions.operator_id             > staff.id
parking_tickets.session_id               > parking_sessions.id
payment_records.session_id               - parking_sessions.id
spot_availability_log.spot_id            > parking_spots.id
spot_availability_log.session_id         > parking_sessions.id
staff.zone_id                            > parking_zones.id
```
