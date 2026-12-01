%%writefile cafe_system.c
/*
 * 카페 주문 및 매장 관리 시스템 (콘솔 기반)
 * - 고객 주문 / 재고 관리 / 관리자 / 파일 저장
 * - 사용 개념: 구조체, 배열, 함수, 포인터, 파일 입출력
 *
 * 메뉴 이름은 공백 없이 입력합니다. (예: 아이스_아메리카노)
 * 관리자 비밀번호: yonsei1234
 */

#define _CRT_SECURE_NO_WARNINGS   /* Visual Studio 경고 제거용 */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#ifdef _WIN32
#include <windows.h>
#endif

/* ===================== 1. 상수 정의 ===================== */
#define MAX_MENU   50
#define MAX_CART   20
#define MAX_ORDER  1000
#define NAME_LEN   30
#define ITEMS_LEN  200
#define MENU_FILE  "menu.txt"
#define ORDER_FILE "orders.txt"
#define ADMIN_PW   "yonsei1234"

/* ===================== 2. 구조체 정의 ===================== */
typedef struct {            /* 메뉴 1개 */
    int  id;                /* 메뉴 번호 (고유) */
    char name[NAME_LEN];    /* 이름 */
    int  price;             /* 가격 */
    int  stock;             /* 재고 */
    int  sold;              /* 누적 판매량 (인기 메뉴용) */
} Menu;

typedef struct {            /* 장바구니 항목 1개 */
    int menuId;
    int qty;
} CartItem;

typedef struct {            /* 주문 기록 1건 */
    int  orderNo;
    char date[11];          /* 예: 2026-11-27 */
    int  total;             /* 할인 전 금액 */
    int  discount;          /* 할인 금액 */
    int  paid;              /* 실제 결제 금액 */
    char items[ITEMS_LEN];  /* 예: 아메리카노x2,라떼x1 */
} Order;

typedef struct {            /* 쿠폰 */
    const char *code;
    int isPercent;          /* 1이면 % 할인, 0이면 정액 할인 */
    int value;
} Coupon;

/* ===================== 3. 전역 변수 ===================== */
Menu     menus[MAX_MENU];
int      menuCount = 0;
int      nextMenuId = 1;

CartItem cart[MAX_CART];
int      cartCount = 0;

Order    orders[MAX_ORDER];
int      orderCount = 0;

Coupon coupons[] = {
    { "WELCOME10", 1, 10 },     /* 10% 할인 */
    { "CAFE1000",  0, 1000 }    /* 1000원 할인 */
};
int couponCount = 2;

/* ===================== 4. 입력 도우미 함수 ===================== */

/* 한 줄을 안전하게 읽는다. 성공 1, 입력 끝(EOF) 0 */
int readLine(char *buf, int size)
{
    if (fgets(buf, size, stdin) == NULL) return 0;
    int len = (int)strlen(buf);
    if (len > 0 && buf[len - 1] == '\n') {
        buf[len - 1] = '\0';
    } else {                    /* 너무 긴 입력: 남은 글자 버리기 */
        int c;
        while ((c = getchar()) != '\n' && c != EOF) { }
    }
    return 1;
}

/* min~max 사이 정수를 받을 때까지 반복 */
int inputInt(const char *prompt, int min, int max)
{
    char buf[64], *end;
    long v;
    while (1) {
        printf("%s", prompt);
        if (!readLine(buf, sizeof(buf))) {
            printf("\n입력이 종료되어 프로그램을 끝냅니다.\n");
            exit(0);
        }
        v = strtol(buf, &end, 10);
        if (end == buf || *end != '\0') {
            printf("  ! 숫자만 입력해 주세요.\n");
        } else if (v < min || v > max) {
            printf("  ! %d ~ %d 사이의 값을 입력해 주세요.\n", min, max);
        } else {
            return (int)v;
        }
    }
}

/* 비어 있지 않은 문자열을 받는다. 공백은 _ 로 바꾼다. */
void inputString(const char *prompt, char *out, int size)
{
    char buf[128];
    while (1) {
        printf("%s", prompt);
        if (!readLine(buf, sizeof(buf))) exit(0);
        if (strlen(buf) == 0) { printf("  ! 빈 값은 안 됩니다.\n"); continue; }
        if ((int)strlen(buf) >= size) { printf("  ! 너무 깁니다.\n"); continue; }
        for (int i = 0; buf[i]; i++) if (buf[i] == ' ') buf[i] = '_';
        strcpy(out, buf);
        return;
    }
}

void getToday(char *out)   /* 오늘 날짜를 "YYYY-MM-DD"로 */
{
    time_t t = time(NULL);
    strftime(out, 11, "%Y-%m-%d", localtime(&t));
}

/* ===================== 5. 메뉴 검색 / 출력 ===================== */

/* id로 메뉴를 찾아 주소(포인터)를 돌려준다. 없으면 NULL */
Menu *findMenuById(int id)
{
    for (int i = 0; i < menuCount; i++)
        if (menus[i].id == id) return &menus[i];
    return NULL;
}

void showMenu(void)
{
    printf("\n========== 메뉴 ==========\n");
    printf("번호  이름                가격     재고\n");
    printf("--------------------------------------\n");
    if (menuCount == 0) printf("(등록된 메뉴가 없습니다)\n");
    for (int i = 0; i < menuCount; i++) {
        Menu *m = &menus[i];
        if (m->stock == 0)
            printf("%-4d  %-18s %6d원  [품절]\n", m->id, m->name, m->price);
        else
            printf("%-4d  %-18s %6d원  %d개\n", m->id, m->name, m->price, m->stock);
    }
    printf("======================================\n");
}

/* ===================== 6. 파일 저장 / 불러오기 ===================== */

void loadDefaultMenus(void)
{
    const char *names[]  = { "아메리카노", "카페라떼", "카푸치노", "녹차라떼", "치즈케이크" };
    int         prices[] = { 3000, 3500, 3500, 4000, 5500 };
    for (int i = 0; i < 5; i++) {
        menus[i].id = i + 1;
        strcpy(menus[i].name, names[i]);
        menus[i].price = prices[i];
        menus[i].stock = 20;
        menus[i].sold  = 0;
    }
    menuCount  = 5;
    nextMenuId = 6;
}

void saveMenus(void)
{
    FILE *fp = fopen(MENU_FILE, "w");
    if (fp == NULL) { printf("! 메뉴 파일을 저장할 수 없습니다.\n"); return; }
    for (int i = 0; i < menuCount; i++)
        fprintf(fp, "%d %s %d %d %d\n", menus[i].id, menus[i].name,
                menus[i].price, menus[i].stock, menus[i].sold);
    fclose(fp);
}

void saveOrders(void)
{
    FILE *fp = fopen(ORDER_FILE, "w");
    if (fp == NULL) { printf("! 주문 파일을 저장할 수 없습니다.\n"); return; }
    for (int i = 0; i < orderCount; i++)
        fprintf(fp, "%d %s %d %d %d %s\n", orders[i].orderNo, orders[i].date,
                orders[i].total, orders[i].discount, orders[i].paid, orders[i].items);
    fclose(fp);
}

void loadMenus(void)
{
    FILE *fp = fopen(MENU_FILE, "r");
    if (fp == NULL) {               /* 처음 실행: 기본 메뉴 생성 */
        loadDefaultMenus();
        saveMenus();
        return;
    }
    menuCount = 0;
    while (menuCount < MAX_MENU &&
           fscanf(fp, "%d %29s %d %d %d", &menus[menuCount].id, menus[menuCount].name,
                  &menus[menuCount].price, &menus[menuCount].stock,
                  &menus[menuCount].sold) == 5) {
        if (menus[menuCount].id >= nextMenuId) nextMenuId = menus[menuCount].id + 1;
        menuCount++;
    }
    fclose(fp);
}

void loadOrders(void)
{
    FILE *fp = fopen(ORDER_FILE, "r");
    if (fp == NULL) return;         /* 아직 주문 기록 없음 */
    orderCount = 0;
    while (orderCount < MAX_ORDER &&
           fscanf(fp, "%d %10s %d %d %d %199s", &orders[orderCount].orderNo,
                  orders[orderCount].date, &orders[orderCount].total,
                  &orders[orderCount].discount, &orders[orderCount].paid,
                  orders[orderCount].items) == 6)
        orderCount++;
    fclose(fp); 
}

/* ===================== 7. 고객: 장바구니 ===================== */

int cartQtyOf(int menuId)   /* 장바구니에 이미 담긴 수량 */
{
    for (int i = 0; i < cartCount; i++)
        if (cart[i].menuId == menuId) return cart[i].qty;
    return 0;
}

int cartTotal(void)
{
    int sum = 0;
    for (int i = 0; i < cartCount; i++) {
        Menu *m = findMenuById(cart[i].menuId);
        if (m) sum += m->price * cart[i].qty;
    }
    return sum;
}

void showCart(void)
{
    printf("\n---------- 장바구니 ----------\n");
    if (cartCount == 0) { printf("(비어 있습니다)\n"); return; }
    for (int i = 0; i < cartCount; i++) {
        Menu *m = findMenuById(cart[i].menuId);
        printf("%d) %-16s %6d원 x %d = %7d원\n", i + 1, m->name, m->price,
               cart[i].qty, m->price * cart[i].qty);
    }
    printf("------------------------------\n");
    printf("합계: %d원\n", cartTotal());
}

void addToCart(void)
{
    showMenu();
    int id = inputInt("담을 메뉴 번호 (0=취소): ", 0, 99999);
    if (id == 0) return;

    Menu *m = findMenuById(id);
    if (m == NULL)   { printf("  ! 없는 메뉴 번호입니다.\n"); return; }
    if (m->stock == 0) { printf("  ! '%s'는 품절입니다.\n", m->name); return; }

    int qty = inputInt("수량: ", 1, 999);
    int already = cartQtyOf(id);

    /* 재고 부족이면 주문 제한 */
    if (qty + already > m->stock) {
        printf("  ! 재고 부족: 남은 재고 %d개 (장바구니에 이미 %d개)\n", m->stock, already);
        return;
    }
    for (int i = 0; i < cartCount; i++) {
        if (cart[i].menuId == id) {
            cart[i].qty += qty;
            printf("  → '%s' %d개 추가되었습니다.\n", m->name, qty);
            return;
        }
    }
    if (cartCount >= MAX_CART) { printf("  ! 장바구니가 가득 찼습니다.\n"); return; }
    cart[cartCount].menuId = id;
    cart[cartCount].qty    = qty;
    cartCount++;
    printf("  → '%s' %d개 담았습니다.\n", m->name, qty);
}

void removeFromCart(void)
{
    if (cartCount == 0) { printf("  ! 장바구니가 비어 있습니다.\n"); return; }
    showCart();
    int no = inputInt("뺄 항목 번호 (0=취소): ", 0, cartCount);
    if (no == 0) return;
    for (int i = no - 1; i < cartCount - 1; i++) cart[i] = cart[i + 1];
    cartCount--;
    printf("  → 삭제했습니다.\n");
}

/* ===================== 8. 고객: 결제 ===================== */
int calcCouponDiscount(const char *code, int total)
{
    for (int i = 0; i < couponCount; i++) {
        if (strcmp(coupons[i].code, code) == 0) {
            int d = coupons[i].isPercent ? total * coupons[i].value / 100
                                         : coupons[i].value;
            return d > total ? total : d;
        }
    }
    return -1;
}

void checkout(void)
{
    if (cartCount == 0) { printf("  ! 장바구니가 비어 있습니다.\n"); return; }
    showCart();

    int total = cartTotal();
    int discount = 0;

    if (inputInt("쿠폰을 사용하시겠습니까? (1=예, 0=아니오): ", 0, 1) == 1) {
        char code[32];
        inputString("쿠폰 코드: ", code, sizeof(code));
        int d = calcCouponDiscount(code, total);
        if (d < 0) printf("  ! 유효하지 않은 쿠폰입니다. 할인 없이 진행합니다.\n");
        else { discount = d; printf("  → %d원 할인 적용!\n", discount); }
    }
    int paid = total - discount;
    printf("\n결제 금액: %d원 (합계 %d - 할인 %d)\n", paid, total, discount);

    if (inputInt("결제하시겠습니까? (1=결제, 0=취소): ", 0, 1) == 0) {
        printf("  → 결제를 취소했습니다.\n");
        return;
    }

    int method = inputInt("결제 수단 (1=카드, 2=현금): ", 1, 2);
    int change = 0;
    if (method == 2) {
        int cash;
        while ((cash = inputInt("받은 금액: ", 0, 10000000)) < paid)
            printf("  ! %d원이 부족합니다.\n", paid - cash);
        change = cash - paid;
    }

    for (int i = 0; i < cartCount; i++) {
        Menu *m = findMenuById(cart[i].menuId);
        if (m == NULL || m->stock < cart[i].qty) {
            printf("  ! 재고가 변경되어 결제할 수 없습니다. 장바구니를 확인해 주세요.\n");
            return;
        }
    }
    if (orderCount >= MAX_ORDER) { printf("  ! 주문 기록 공간이 가득 찼습니다.\n"); return; }

    Order *o = &orders[orderCount];
    o->orderNo = (orderCount == 0) ? 1 : orders[orderCount - 1].orderNo + 1;
    getToday(o->date);
    o->total = total;
    o->discount = discount;
    o->paid = paid;
    o->items[0] = '\0';

    for (int i = 0; i < cartCount; i++) {
        Menu *m = findMenuById(cart[i].menuId);
        m->stock -= cart[i].qty;
        m->sold  += cart[i].qty;
        char piece[64];
        snprintf(piece, sizeof(piece), "%s%sx%d", i > 0 ? "," : "", m->name, cart[i].qty);
        if (strlen(o->items) + strlen(piece) < ITEMS_LEN) strcat(o->items, piece);
    }
    orderCount++;

    printf("\n========== 영수증 ==========\n");
    printf("주문번호: %d   날짜: %s\n", o->orderNo, o->date);
    printf("주문내역: %s\n", o->items);
    printf("합계 %d원 / 할인 %d원 / 결제 %d원\n", total, discount, paid);
    if (method == 2) printf("거스름돈: %d원\n", change);
    printf("감사합니다!\n============================\n");

    cartCount = 0;
    saveMenus();
    saveOrders();
}

void customerMode(void)
{
    cartCount = 0;
    while (1) {
        printf("\n===== 고객 주문 =====\n");
        printf("1. 메뉴 보기\n2. 장바구니에 담기\n3. 장바구니 보기\n");
        printf("4. 장바구니에서 빼기\n5. 결제하기\n0. 처음으로\n");
        int sel = inputInt("선택: ", 0, 5);
        if (sel == 0) {
            if (cartCount > 0) printf("  (장바구니가 비워집니다)\n");
            cartCount = 0;
            return;
        }
        switch (sel) {
            case 1: showMenu();       break;
            case 2: addToCart();      break;
            case 3: showCart();       break; 
            case 4: removeFromCart(); break;
            case 5: checkout();       break;
        }
    }
}

/* ===================== 9. 관리자: 메뉴 / 재고 ===================== */
void addMenu(void)
{
    if (menuCount >= MAX_MENU) { printf("  ! 더 이상 등록할 수 없습니다.\n"); return; }
    Menu *m = &menus[menuCount];
    inputString("메뉴 이름(공백 없이): ", m->name, NAME_LEN);
    for (int i = 0; i < menuCount; i++)
        if (strcmp(menus[i].name, m->name) == 0) {
            printf("  ! 이미 있는 이름입니다.\n");
            return;
        }
    m->price = inputInt("가격: ", 1, 1000000);
    m->stock = inputInt("초기 재고: ", 0, 9999);
    m->sold  = 0;
    m->id    = nextMenuId++;
    menuCount++;
    saveMenus();
    printf("  → 등록 완료 (번호 %d)\n", m->id);
}

void editMenu(void)
{
    showMenu();
    int id = inputInt("수정할 메뉴 번호 (0=취소): ", 0, 99999);
    if (id == 0) return;
    Menu *m = findMenuById(id);
    if (m == NULL) { printf("  ! 없는 메뉴입니다.\n"); return; }

    int sel = inputInt("1=이름 수정, 2=가격 수정: ", 1, 2);
    if (sel == 1) inputString("새 이름: ", m->name, NAME_LEN);
    else          m->price = inputInt("새 가격: ", 1, 1000000);
    saveMenus();
    printf("  → 수정 완료\n");
}

void deleteMenu(void)
{
    showMenu();
    int id = inputInt("삭제할 메뉴 번호 (0=취소): ", 0, 99999);
    if (id == 0) return;
    Menu *m = findMenuById(id);
    if (m == NULL) { printf("  ! 없는 메뉴입니다.\n"); return; }
    if (inputInt("정말 삭제할까요? (1=예, 0=아니오): ", 0, 1) == 0) return;

    int idx = (int)(m - menus);
    for (int i = idx; i < menuCount - 1; i++) menus[i] = menus[i + 1];
    menuCount--;
    saveMenus();
    printf("  → 삭제 완료\n");
}

void manageStock(void)
{
    showMenu();
    int id = inputInt("재고를 조정할 메뉴 번호 (0=취소): ", 0, 99999);
    if (id == 0) return;
    Menu *m = findMenuById(id);
    if (m == NULL) { printf("  ! 없는 메뉴입니다.\n"); return; }

    printf("현재 재고: %d개\n", m->stock);
    int sel = inputInt("1=재고 추가, 2=재고를 특정 값으로 수정: ", 1, 2);
    if (sel == 1) m->stock += inputInt("추가할 수량: ", 1, 9999);
    else          m->stock  = inputInt("새 재고 수량: ", 0, 9999);
    saveMenus();
    printf("  → 현재 재고: %d개\n", m->stock);
}

/* ===================== 10. 관리자: 주문 / 매출 ===================== */
void showOrders(void)
{
    printf("\n========== 주문 내역 ==========\n");
    if (orderCount == 0) { printf("(주문 기록이 없습니다)\n"); return; }
    for (int i = 0; i < orderCount; i++)
        printf("#%d [%s] %s | 합계 %d, 할인 %d, 결제 %d원\n", orders[i].orderNo,
               orders[i].date, orders[i].items, orders[i].total,
               orders[i].discount, orders[i].paid);
}

void showSales(void)
{
    long sum = 0;
    for (int i = 0; i < orderCount; i++) sum += orders[i].paid;
    printf("\n========== 매출 ==========\n");
    printf("총 주문 수: %d건\n누적 매출: %ld원\n", orderCount, sum);
}

void showDailySales(void)
{
    printf("\n========== 날짜별 매출 ==========\n");
    if (orderCount == 0) { printf("(기록 없음)\n"); return; }
    for (int i = 0; i < orderCount; i++) {
        int seen = 0;
        for (int j = 0; j < i; j++)
            if (strcmp(orders[j].date, orders[i].date) == 0) { seen = 1; break; }
        if (seen) continue;

        int cnt = 0; long sum = 0;
        for (int j = 0; j < orderCount; j++)
            if (strcmp(orders[j].date, orders[i].date) == 0) { cnt++; sum += orders[j].paid; }
        printf("%s : %d건, %ld원\n", orders[i].date, cnt, sum);
    }
}

void showPopular(void)
{
    Menu *arr[MAX_MENU];
    for (int i = 0; i < menuCount; i++) arr[i] = &menus[i];

    for (int i = 0; i < menuCount - 1; i++)
        for (int j = 0; j < menuCount - 1 - i; j++)
            if (arr[j]->sold < arr[j + 1]->sold) {
                Menu *tmp = arr[j]; arr[j] = arr[j + 1]; arr[j + 1] = tmp;
            }

    printf("\n========== 인기 메뉴 TOP 5 ==========\n");
    int n = menuCount < 5 ? menuCount : 5;
    for (int i = 0; i < n; i++)
        printf("%d위  %-16s 판매 %d개\n", i + 1, arr[i]->name, arr[i]->sold);
}

void adminMode(void)
{
    char pw[64];
    int ok = 0;
    for (int tries = 0; tries < 3 && !ok; tries++) {
        printf("관리자 비밀번호: ");
        if (!readLine(pw, sizeof(pw))) exit(0);
        if (strcmp(pw, ADMIN_PW) == 0) ok = 1;
        else printf("  ! 비밀번호가 틀렸습니다. (%d/3)\n", tries + 1);
    }
    if (!ok) return;

    while (1) {
        printf("\n===== 관리자 =====\n");
        printf("1. 메뉴 등록\n2. 메뉴 수정\n3. 메뉴 삭제\n4. 재고 조회\n");
        printf("5. 재고 추가/수정\n6. 주문 내역\n7. 누적 매출\n");
        printf("8. 날짜별 매출\n9. 인기 메뉴\n0. 처음으로\n");
        int sel = inputInt("선택: ", 0, 9);
        switch (sel) {
            case 0: return;
            case 1: addMenu();        break;
            case 2: editMenu();       break;
            case 3: deleteMenu();     break;
            case 4: showMenu();       break;
            case 5: manageStock();    break;
            case 6: showOrders();     break; 
            case 7: showSales();      break;
            case 8: showDailySales(); break;
            case 9: showPopular();    break;
        }
    }
}

/* ===================== 11. main ===================== */
int main(void)
{
#ifdef _WIN32
    SetConsoleOutputCP(CP_UTF8);
    SetConsoleCP(CP_UTF8);
#endif
    loadMenus();
    loadOrders();

    while (1) {
        printf("\n######## 카페 주문 및 매장 관리 시스템 ########\n");
        printf("1. 고객 주문\n2. 관리자\n0. 종료\n");
        int sel = inputInt("선택: ", 0, 2);
        if (sel == 1) customerMode();
        else if (sel == 2) adminMode();
        else break;
    }
    saveMenus();
    saveOrders();
    printf("프로그램을 종료합니다. 데이터가 저장되었습니다.\n");
    return 0;
}
