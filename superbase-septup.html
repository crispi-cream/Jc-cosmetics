
-- CONFIGURACION DE J.C COSMETICS

create table if not exists public.orders (
  id uuid primary key default gen_random_uuid(),
  customer_name text not null,
  customer_email text not null,
  customer_city text not null,
  notes text default '',
  items jsonb not null,
  total numeric(10,2) not null,
  payment_method text not null,
  status text not null default 'Nuevo',
  created_at timestamptz not null default now()
);

create table if not exists public.admin_users (
  user_id uuid primary key references auth.users(id) on delete cascade
);

alter table public.orders enable row level security;
alter table public.admin_users enable row level security;

create or replace function public.is_jc_admin()
returns boolean
language sql
stable
security definer
set search_path = public
as $$
  select exists (
    select 1
    from public.admin_users
    where user_id = auth.uid()
  );
$$;

revoke all on function public.is_jc_admin() from public;
grant execute on function public.is_jc_admin() to authenticated;

grant insert on public.orders to anon, authenticated;
grant select, update on public.orders to authenticated;

create policy "Public can submit orders"
on public.orders
for insert
to anon, authenticated
with check (
  char_length(customer_name) between 1 and 70
  and char_length(customer_email) <= 254
  and char_length(customer_city) between 1 and 90
  and char_length(notes) <= 250
);

create policy "Only admins can read orders"
on public.orders
for select
to authenticated
using (public.is_jc_admin());

create policy "Only admins can update orders"
on public.orders
for update
to authenticated
using (public.is_jc_admin())
with check (public.is_jc_admin());
