select temp.codcliente, temp.cantidad,temp.nrolibros,temp.xdesc,temp.importe,temp.mdesc,(temp.importe-temp.mdesc) totalpago
from
(select temp.codcliente, temp.cantidad,temp.nrolibros,temp.xdesc,temp.importe,(temp.xdesc*temp.importe) mdesc
from
(select temp1.codcliente, temp1.cantidad,temp1.nrolibros,temp1.xdesc,nvl(temp2.n, 0) importe
from
(select *
from
(select temp.codcliente, temp.cantidad,temp.nrolibros,0 xdesc
from
(select temp1.codcliente, temp1.cantidad,nvl(temp2.n, 0) nrolibros
from
(select c.codcliente, nvl(temp.nropedidos, 0) cantidad
from
(select codcliente
from cliente) c
left join
(select codcliente, count(*) nropedidos
from pedido
group by codcliente) temp
on c.codcliente=temp.codcliente) temp1
left join
(select p.codcliente, sum(pl.cantidad) n
from pedido p, pedido_libros pl
where p.nropedido = pl.nropedido
group by p.codcliente) temp2
on temp1.codcliente=temp2.codcliente) temp) a
where a.nrolibros<15

union

select *
from
(select temp.codcliente, temp.cantidad,temp.nrolibros,0.10 xdesc
from
(select temp1.codcliente, temp1.cantidad,nvl(temp2.n, 0) nrolibros
from
(select c.codcliente, nvl(temp.nropedidos, 0) cantidad
from
(select codcliente
from cliente) c
left join
(select codcliente, count(*) nropedidos
from pedido
group by codcliente) temp
on c.codcliente=temp.codcliente) temp1
left join
(select p.codcliente, sum(pl.cantidad) n
from pedido p, pedido_libros pl
where p.nropedido = pl.nropedido
group by p.codcliente) temp2
on temp1.codcliente=temp2.codcliente) temp) a
where a.nrolibros>=15  and a.nrolibros<35 



union


select *
from
(select temp.codcliente, temp.cantidad,temp.nrolibros,0.25 xdesc
from
(select temp1.codcliente, temp1.cantidad,nvl(temp2.n, 0) nrolibros
from
(select c.codcliente, nvl(temp.nropedidos, 0) cantidad
from
(select codcliente
from cliente) c
left join
(select codcliente, count(*) nropedidos
from pedido
group by codcliente) temp
on c.codcliente=temp.codcliente) temp1
left join
(select p.codcliente, sum(pl.cantidad) n
from pedido p, pedido_libros pl
where p.nropedido = pl.nropedido
group by p.codcliente) temp2
on temp1.codcliente=temp2.codcliente) temp) a
where a.nrolibros>=35) temp1

left join


(select p.codcliente, sum(l.precio*pl.cantidad) n
from libro l, pedido p, pedido_libros pl
where p.nropedido=pl.nropedido and pl.codlibro=l.codlibro
group by p.codcliente) temp2

on temp1.codcliente=temp2.codcliente) temp
order by temp.codcliente)temp


