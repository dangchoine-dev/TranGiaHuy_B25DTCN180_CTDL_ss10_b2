Phan tich bai Bang chuyen dong goi Tiki

1. Sau 4 lan enqueue TK201, TK202, TK203, TK204 bang insert(0, order) thi _items la ['TK204', 'TK203', 'TK202', 'TK201']. Don dung dau hang (se lay ra truoc) nam o cuoi list (chi so -1), nhung peek() lai doc _items[0] nen bi in nham thanh TK204.

2. take_batch(3) lan 2 bi loi vi vong for chay co dinh 3 lan va goi thang pop() ma khong kiem tra list con hang hay khong. Luc do chi con 1 don TK204, lay xong bi rong nen pop() tiep la bao IndexError. Sua thanh vong while len(batch) < k and self._items: de het don thi tu dung.

3. Moi lan goi insert(0, order) khi co m don thi list phai dich het m phan tu sang phai. Them 200.000 don thi tong so lan dich la n*(n-1)/2, khoang gan 20 ty lan (O(n^2)). Khi so don tang gap doi tu 20.000 len 40.000 va 80.000 thi thoi gian chay tang khoang 4 lan.

4. Em doi self._items sang collections.deque de enqueue dung append(), dequeue dung popleft(), peek doc _items[0]. Ca 3 deu O(1). Cac ham can sua lai la __init__, enqueue, dequeue, take_batch.

5. Sau khi sua, take_batch(k) co do phuc tap O(min(k, n)), viet gon la O(k) vi moi lan popleft() chi ton O(1).

6. Bon bo du lieu thu:
- Hang rong: dequeue() -> None, peek() -> None, take_batch(3) -> [], size() -> 0
- Lo lon hon so don (co TK1, TK2 ma goi take_batch(5)): tra ['TK1', 'TK2'], size() -> 0
- Lo bang 0 (co TK1, TK2 ma goi take_batch(0)): tra [], size() -> 2
- Them xen ke lay (enqueue A, B; dequeue -> A; enqueue C; take_batch(2) -> ['B', 'C']): size() -> 0

7. Neu giu list ma them cuoi (append), lay dau (pop(0)) thi enqueue nhanh O(1) nhung dequeue lai cham O(n) do phai dich ca day sang trai. Tinh tong ca qua trinh them va lay het van la O(n^2). Ca 2 cach dung list deu khong dat.