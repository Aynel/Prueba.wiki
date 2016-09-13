1.

CREATE OR REPLACE FUNCTION nroPedidos(xcodcliente IN number)
RETURN number
IS
r1 number;
BEGIN
select count(*) INTO r1
from pedido p
where p.codcliente = xcodcliente
group by codcliente;
RETURN r1;
END nroPedidos;

Select codcliente,nombre,nvl(nropedidos(codcliente),0) cantidad
from cliente
order by nombre

2.

select c.codcliente, c.nombre, nvl(temp.nropedidos, 0) cantidad
from
(select codcliente, nombre
from cliente) c
left join
(select codcliente, count(*) nropedidos
from pedido
group by codcliente) temp
on c.codcliente=temp.codcliente
order by nombre

3.

CREATE OR REPLACE FUNCTION obt_nro_autores RETURN number
IS
r1 number;
BEGIN
select count(*) INTO r1
from autor;
return r1;
END obt_nro_autores;

CREATE OR REPLACE FUNCTION obt_nro_clientes RETURN number
IS
r1 number;
BEGIN
select count(*) INTO r1
from cliente;
return r1;
END obt_nro_clientes;

CREATE OR REPLACE FUNCTION obt_nro_libros RETURN number
IS
r1 number;
BEGIN
select count(*) INTO r1
from libro;
return r1;
END obt_nro_libros;

select obt_nro_autores() NroAutores, obt_nro_clientes() NroClientes, obt_nro_libros() NroLibros
from DUAL

4.

select *
from
(select count(*) NroAutores from autor),
(select count(*) NroClientes from cliente),
(select count(*) NroLibros from libro)


1...


CREATE OR REPLACE FUNCTION nroLibros(xcodcliente IN number)
RETURN number
IS
r1 number;
BEGIN
select sum(pl.cantidad) INTO r1
from pedido p, pedido_libros pl
where p.nropedido = pl.nropedido and p.codcliente=xcodcliente
group by p.codcliente;
RETURN r1;
END nroLibros;

select p.codcliente, sum(pl.cantidad)
from pedido p, pedido_libros pl
where p.nropedido = pl.nropedido
group by p.codcliente

select codcliente, nvl(nroLibros(codcliente),0)
from cliente

	***********************************************

CREATE OR REPLACE FUNCTION XDesc(xCant IN number)
RETURN number
IS
r1 number;
r2 number;
r3 number;
BEGIN
r1 := 0;
r2 := 15;
r3 := 35;
IF xCant >= r2 THEN r1 := 0.10; END IF;
IF xCant >= r3 THEN r1 := 0.25; END IF;
RETURN r1;
END xDesc;

select xDesc(23)
from Dual

	***********************************************

CREATE OR REPLACE FUNCTION Importe(xCodCliente IN number)
RETURN number
IS
r1 number;
BEGIN
select sum(l.precio*pl.cantidad) INTO r1
from libro l, pedido p, pedido_libros pl
where p.nropedido=pl.nropedido and pl.codlibro=l.codlibro and p.codcliente=xCodCliente
group by p.codcliente;
RETURN r1;
END Importe;

select p.codcliente, sum(l.precio*pl.cantidad)
from libro l, pedido p, pedido_libros pl
where p.nropedido=pl.nropedido and pl.codlibro=l.codlibro
group by p.codcliente

select Importe(1004)
from Dual

	********************************************************

CREATE OR REPLACE FUNCTION MDesc(xImporte IN number, xDesc IN number)
RETURN number
IS
r1 number;
r2 number;
BEGIN
r2 := 0;
IF xDesc = r2 THEN r1 := 0; 
ELSE r1 := xImporte * xDesc;
END IF;
RETURN r1;
END MDesc;

select MDesc(1735, 0.25)
from Dual

	*********************************************************

select
c.codcliente, 
nvl(nroPedidos(c.codcliente), 0) NroPedidos, 
nvl(NroLibros(c.codcliente),0) nroLibros, 
xDesc(NroLibros(c.codcliente)) cDesc, 
nvl(Importe(c.codcliente),0 )Importe, 
MDesc(Importe(c.codcliente), xDesc(NroLibros(c.codcliente))) Mdesc,
nvl((Importe(c.codcliente) - MDesc(Importe(c.codcliente), xDesc(NroLibros(c.codcliente)))),0 )TotalPago
from cliente c