# ============================================================
#   3D SHAHAR O'YINI  (Ursina engine)
#   O'rnatish:   pip install ursina
#   Ishga tushirish: PyCharm'da shu faylni Run qiling
# ============================================================
from ursina import *
from ursina.shaders import lit_with_shadows_shader
import math, random, re

app = Ursina(title="Shahar o'yini")
window.exit_button.visible = False
camera.fov = 75


def rang(r, g, b, a=255):
    return color.Color(r / 255, g / 255, b / 255, a / 255)


def qoraytir(c, f):
    return color.Color(c[0] * f, c[1] * f, c[2] * f, 1)


def kub(**kw):
    kw.setdefault('model', 'cube')
    return Entity(shader=lit_with_shadows_shader, **kw)


def burchak_lerp(a, b, t):
    d = (b - a + 180) % 360 - 180
    return a + d * min(1, t)


def oldinga(burchak):
    r = math.radians(burchak)
    return Vec3(math.sin(r), 0, math.cos(r))


# ---------------- Yorug'lik va yer ----------------
quyosh = DirectionalLight(shadows=False)
quyosh.look_at(Vec3(0.5, -1, 0.8))
AmbientLight(color=rang(150, 150, 160))
yer = kub(model='plane', scale=(400, 1, 400), texture='white_cube', texture_scale=(200, 200))

# ---------------- Shaharlar ----------------
SHAHARLAR = [
    dict(nom="Toshkent", osmon=rang(135, 195, 240), yer=rang(80, 140, 70), baland=(8, 32), gumbaz=0.0, park=0.15,
         bino=[rang(170, 190, 210), rang(120, 150, 180), rang(205, 205, 210), rang(90, 110, 140)]),
    dict(nom="Samarqand", osmon=rang(150, 205, 250), yer=rang(190, 170, 120), baland=(4, 10), gumbaz=0.45, park=0.1,
         bino=[rang(210, 180, 130), rang(195, 160, 110), rang(225, 200, 150)]),
    dict(nom="Buxoro", osmon=rang(170, 210, 240), yer=rang(200, 175, 125), baland=(3, 8), gumbaz=0.5, park=0.08,
         bino=[rang(200, 165, 115), rang(185, 150, 100), rang(215, 190, 140)]),
    dict(nom="Xiva", osmon=rang(190, 215, 235), yer=rang(185, 150, 100), baland=(3, 7), gumbaz=0.35, park=0.05,
         bino=[rang(175, 130, 85), rang(160, 115, 75), rang(195, 150, 100)]),
    dict(nom="Andijon", osmon=rang(120, 185, 235), yer=rang(70, 150, 60), baland=(4, 14), gumbaz=0.1, park=0.25,
         bino=[rang(230, 120, 110), rang(240, 200, 100), rang(120, 190, 160), rang(220, 220, 220)]),
    dict(nom="Namangan", osmon=rang(140, 200, 240), yer=rang(90, 160, 70), baland=(4, 12), gumbaz=0.1, park=0.35,
         bino=[rang(240, 180, 190), rang(200, 220, 240), rang(250, 240, 200)]),
    dict(nom="Farg'ona", osmon=rang(130, 190, 230), yer=rang(85, 145, 75), baland=(5, 18), gumbaz=0.05, park=0.25,
         bino=[rang(180, 200, 180), rang(210, 180, 160), rang(160, 170, 200)]),
    dict(nom="Nukus", osmon=rang(240, 170, 120), yer=rang(200, 180, 140), baland=(3, 10), gumbaz=0.1, park=0.05,
         bino=[rang(220, 210, 190), rang(190, 180, 160), rang(170, 160, 150)]),
]
YOLLAR = [-60, -40, -20, 0, 20, 40, 60]   # yo'llar markazi
BLOKLAR = [-50, -30, -10, 10, 30, 50]     # mahallalar markazi
DOKON_ESHIK = Vec3(10, 0, 3.5)            # do'kon eshigi oldi
shahar_obyektlari, binolar, mashinalar = [], [], []
joriy_shahar = 0
pul = 50


def o(e):
    shahar_obyektlari.append(e)
    return e


def zamin(x, z):
    """Oyoq ostidagi balandlik: yo'l = 0, trotuar = 0.12"""
    if abs(x) > 63 or abs(z) > 63:
        return 0
    for c in (x, z):
        m = c % 20
        if m < 3 or m > 17:
            return 0
    return 0.12


def toqnash(x, z, r=0.35):
    if abs(x) > 68 or abs(z) > 68:
        return True
    for x1, x2, z1, z2 in binolar:
        if x1 - r < x < x2 + r and z1 - r < z < z2 + r:
            return True
    return False


def bino_qur(s, x, z, w, d):
    h = random.uniform(*s['baland'])
    c = random.choice(s['bino'])
    o(kub(scale=(w, h, d), position=(x, h / 2, z), color=c, texture='white_cube',
          texture_scale=(max(1, round(w / 2)), max(1, round(h / 2)))))
    o(kub(scale=(w + 0.3, 0.3, d + 0.3), position=(x, h + 0.15, z), color=qoraytir(c, 0.75)))
    o(kub(scale=(1.2, 2.2, 0.1), position=(x, 1.1, z - d / 2 - 0.05), color=rang(70, 45, 30)))  # eshik
    if random.random() < s['gumbaz']:
        o(kub(model='sphere', scale=(w * 0.7, w * 0.6, d * 0.7), position=(x, h + 0.3, z), color=rang(40, 120, 200)))
        if random.random() < 0.35:  # minora
            mx, mz = x + w / 2 - 0.7, z + d / 2 - 0.7
            o(kub(scale=(1.2, h * 1.7, 1.2), position=(mx, h * 0.85, mz), color=qoraytir(c, 0.9)))
            o(kub(model='sphere', scale=1.6, position=(mx, h * 1.7, mz), color=rang(40, 120, 200)))
    binolar.append((x - w / 2, x + w / 2, z - d / 2, z + d / 2))


def park_qur(bx, bz):
    o(kub(scale=(13, 0.14, 13), position=(bx, 0.07, bz), color=rang(70, 160, 70)))
    for _ in range(random.randint(4, 7)):
        x, z = bx + random.uniform(-5, 5), bz + random.uniform(-5, 5)
        o(kub(scale=(0.4, 2.2, 0.4), position=(x, 1.1, z), color=rang(110, 70, 40)))
        o(kub(model='sphere', scale=random.uniform(2.2, 3.2), position=(x, 2.9, z), color=rang(40, 130, 50)))
        binolar.append((x - 0.2, x + 0.2, z - 0.2, z + 0.2))


def dokon_qur():
    x, z = 10, 10
    o(kub(scale=(10, 5, 10), position=(x, 2.5, z), color=rang(240, 235, 220)))
    o(kub(scale=(10.4, 0.4, 10.4), position=(x, 5.2, z), color=rang(200, 60, 60)))
    o(kub(scale=(6, 2.6, 0.1), position=(x, 2.2, z - 5.05), color=rang(150, 210, 240)))   # vitrina
    o(kub(scale=(1.6, 2.4, 0.12), position=(x + 3.8, 1.2, z - 5.06), color=rang(90, 60, 40)))  # eshik
    o(kub(scale=(9, 1.4, 0.3), position=(x, 6.2, z - 4.9), color=rang(255, 210, 50)))      # yozuv taxtasi
    yozuv = o(Entity(position=(x, 6.2, z - 5.1)))
    Text("DO'KON", parent=yozuv, scale=45, origin=(0, 0), color=color.black)
    binolar.append((x - 5, x + 5, z - 5, z + 5))


def shahar_qur(i):
    global joriy_shahar
    joriy_shahar = i
    for e in shahar_obyektlari:
        destroy(e)
    shahar_obyektlari.clear()
    binolar.clear()
    mashinalar.clear()
    s = SHAHARLAR[i]
    random.seed(i * 1000 + 7)
    window.color = s['osmon']
    yer.color = s['yer']
    for r in YOLLAR:
        o(kub(scale=(132, 0.05, 6), position=(0, 0.02, r), color=rang(55, 55, 60)))
        o(kub(scale=(6, 0.05, 132), position=(r, 0.02, 0), color=rang(55, 55, 60)))
        o(kub(scale=(132, 0.06, 0.15), position=(0, 0.03, r), color=rang(230, 210, 100)))
        o(kub(scale=(0.15, 0.06, 132), position=(r, 0.03, 0), color=rang(230, 210, 100)))
    for bx in BLOKLAR:
        for bz in BLOKLAR:
            o(kub(scale=(14, 0.12, 14), position=(bx, 0.06, bz), color=rang(160, 160, 160)))
            o(kub(scale=(0.15, 4, 0.15), position=(bx + 6.5, 2, bz + 6.5), color=rang(50, 50, 50)))
            o(kub(scale=(0.6, 0.3, 0.6), position=(bx + 6.5, 4.1, bz + 6.5), color=rang(255, 240, 150)))
            if bx == 10 and bz == 10:
                dokon_qur()
            elif random.random() < s['park']:
                park_qur(bx, bz)
            elif random.random() < 0.4:
                bino_qur(s, bx, bz, 11, 11)
            else:
                for dx in (-3.3, 3.3):
                    for dz in (-3.3, 3.3):
                        bino_qur(s, bx + dx, bz + dz, 5.4, 5.4)
    random.seed()
    for _ in range(10):
        o(Yolovchi())
    for _ in range(8):
        mashinalar.append(o(Mashina()))
    # O'yinchining o'z mashinasi (yo'l chetida turibdi)
    mashinalar.append(o(Mashina(park=True, joy=Vec3(7, 0, -1.3), burchak=90, c=rang(220, 20, 60))))
    for _ in range(30):  # tangalar
        r, t = random.choice(YOLLAR), random.uniform(-58, 58)
        o(Tanga(Vec3(r, 1, t) if random.random() < 0.5 else Vec3(t, 1, r)))


# ---------------- Odam (personaj modeli) ----------------
TERI = rang(235, 195, 160)


class Odam(Entity):
    def __init__(self, kiyim=rang(200, 40, 40), shim=rang(30, 50, 110), soch=rang(40, 25, 15), **kw):
        super().__init__(**kw)
        self.tana = t = Entity(parent=self)
        self.kiyim_qismlar = [kub(parent=t, scale=(0.6, 0.7, 0.32), y=1.15, color=kiyim)]
        self.bosh = kub(parent=t, scale=0.42, y=1.72, color=TERI)
        kub(parent=self.bosh, scale=(1.08, 0.3, 1.08), y=0.42, color=soch)
        kub(parent=self.bosh, scale=(1.08, 0.6, 0.25), y=0.15, z=-0.45, color=soch)
        for x in (-0.22, 0.22):
            kub(parent=self.bosh, scale=(0.16, 0.16, 0.05), position=(x, 0.05, 0.51), color=color.black)
        kub(parent=self.bosh, scale=(0.35, 0.06, 0.05), position=(0, -0.25, 0.51), color=rang(150, 60, 60))

        def oyoq(x):
            p = Entity(parent=t, position=(x, 0.8, 0))
            kub(parent=p, scale=(0.26, 0.8, 0.26), y=-0.4, color=shim)
            kub(parent=p, scale=(0.28, 0.12, 0.4), position=(0, -0.76, 0.07), color=rang(30, 30, 30))
            return p

        def qol(x):
            p = Entity(parent=t, position=(x, 1.45, 0))
            self.kiyim_qismlar.append(kub(parent=p, scale=(0.2, 0.62, 0.22), y=-0.31, color=kiyim))
            kub(parent=p, scale=(0.18, 0.16, 0.18), y=-0.68, color=TERI)
            return p

        self.oyoq_c, self.oyoq_o = oyoq(-0.16), oyoq(0.16)
        self.qol_c, self.qol_o = qol(-0.41), qol(0.41)
        self.holat = 'tur'
        self.t = 0

    def jonlantir(self, dt):
        self.t += dt
        t, h = self.t, self.holat
        m = dict(lx=0, rx=0, alx=0, arx=0, alz=4, arz=-4, tx=0, ty=0, tr=0)
        if h == 'yur':
            s = math.sin(t * 9)
            m.update(lx=s * 35, rx=-s * 35, alx=-s * 30, arx=s * 30, ty=abs(s) * 0.05)
        elif h == 'yugur':
            s = math.sin(t * 14)
            m.update(lx=s * 60, rx=-s * 60, alx=-s * 55, arx=s * 55, tx=12, ty=abs(s) * 0.12)
        elif h == 'havo':
            m.update(lx=-40, rx=25, alz=150, arz=-150)
        elif h == 'otir':
            m.update(lx=-90, rx=-90, alx=-40, arx=-40, ty=-0.62)
        elif h == 'yot':
            m.update(tx=-90, ty=0.17, alz=10, arz=-10)
        elif h == 'salom':
            m.update(arz=-150 + math.sin(t * 12) * 25)
        elif h == 'raqs':
            s = math.sin(t * 7)
            m.update(alz=130 + s * 30, arz=-130 + s * 30, lx=s * 30, rx=-s * 30, tr=s * 30, ty=abs(s) * 0.25)
        k = min(1, dt * 14)
        for ent, attr, key in ((self.oyoq_c, 'rotation_x', 'lx'), (self.oyoq_o, 'rotation_x', 'rx'),
                               (self.qol_c, 'rotation_x', 'alx'), (self.qol_o, 'rotation_x', 'arx'),
                               (self.qol_c, 'rotation_z', 'alz'), (self.qol_o, 'rotation_z', 'arz'),
                               (self.tana, 'rotation_x', 'tx'), (self.tana, 'y', 'ty'),
                               (self.tana, 'rotation_y', 'tr')):
            setattr(ent, attr, lerp(getattr(ent, attr), m[key], k))


# ---------------- O'yinchi ----------------
class Oyinchi(Odam):
    def __init__(self):
        super().__init__()
        self.vy = 0
        self.yerda = True
        self.navbat = []
        self.joriy = None
        self.qolda = None
        self.mashina = None
        self.aks = {}       # do'kondan olingan narsalar

    def aksessuar_qosh(self, k):
        b = self.bosh
        e = Entity(parent=b)
        if k == 'shlyapa':
            kub(parent=e, scale=(1.6, 0.08, 1.6), y=0.6, color=rang(40, 30, 25))
            kub(parent=e, scale=(1.05, 0.55, 1.05), y=0.88, color=rang(40, 30, 25))
        elif k == 'kozoynak':
            for x in (-0.22, 0.22):
                kub(parent=e, scale=(0.32, 0.24, 0.05), position=(x, 0.05, 0.54), color=color.black)
            kub(parent=e, scale=(0.2, 0.05, 0.05), position=(0, 0.1, 0.54), color=color.black)
        elif k == 'toj':
            kub(parent=e, scale=(1.1, 0.3, 1.1), y=0.68, color=rang(255, 200, 40))
            for x in (-0.45, 0.45):
                for z in (-0.45, 0.45):
                    kub(parent=e, scale=0.18, position=(x, 0.9, z), color=rang(255, 200, 40))
        elif k == 'ryukzak':
            destroy(e)
            e = kub(parent=self.tana, scale=(0.5, 0.6, 0.25), position=(0, 1.15, -0.3), color=rang(120, 80, 40))
        self.aks[k] = e

    def kiyim_almashtir(self, c):
        for q in self.kiyim_qismlar:
            q.color = c

    def yur_qadam(self, d):
        if not toqnash(self.x + d.x, self.z):
            self.x += d.x
        if not toqnash(self.x, self.z + d.z):
            self.z += d.z

    def amal_bajar(self, dt):
        if self.joriy is None:
            if not self.navbat:
                return False
            self.joriy = self.navbat.pop(0)
            self.joriy['t'] = 0
            self.qolda = None
        a = self.joriy
        a['t'] += dt
        n = a['nom']
        tugadi = False
        if n == 'sakra':
            if not a.get('boshlandi'):
                if self.yerda:
                    self.vy, self.yerda, a['boshlandi'] = 9, False, True
            elif self.yerda:
                tugadi = True
            self.holat = 'havo'
        elif n in ('yot', 'otir'):
            self.holat = n if a['t'] < 1.6 else 'tur'
            tugadi = a['t'] >= 2.2
        elif n in ('yur', 'yugur', 'orqaga'):
            tez = {'yur': 4, 'yugur': 9, 'orqaga': 3}[n]
            q = min(tez * dt, a['masofa'])
            f = oldinga(self.rotation_y) * (-1 if n == 'orqaga' else 1)
            eski = Vec3(self.x, 0, self.z)
            self.yur_qadam(f * q)
            a['masofa'] -= q
            if (Vec3(self.x, 0, self.z) - eski).length() < q * 0.3:
                chat.yoz("Oldinda to'siq bor!")
                tugadi = True
            if a['masofa'] <= 0:
                tugadi = True
            self.holat = 'yugur' if n == 'yugur' else 'yur'
        elif n in ('aylan', 'chapga', 'ongga'):
            kerak = 360 if n == 'aylan' else 90
            qadam = min((540 if n == 'aylan' else 300) * dt, kerak - a.get('bur', 0))
            self.rotation_y += -qadam if n == 'chapga' else qadam
            a['bur'] = a.get('bur', 0) + qadam
            tugadi = a['bur'] >= kerak
            self.holat = 'tur'
        elif n == 'salom':
            self.holat = 'salom'
            tugadi = a['t'] >= 1.5
        elif n == 'raqs':
            self.holat = 'raqs'
            tugadi = a['t'] >= 2.5
        if tugadi:
            self.joriy = None
        return True

    def update(self):
        dt = time.dt
        if self.mashina:  # mashinada ketyapti
            self.position = self.mashina.position
            return
        pol = zamin(self.x, self.z)
        self.vy -= 25 * dt
        self.y += self.vy * dt
        if self.y <= pol:
            self.y, self.vy = pol, 0
        self.yerda = self.y - pol < 0.15 and self.vy <= 0

        band = self.amal_bajar(dt)
        if not band:
            harakat = Vec3(0, 0, 0)
            if not (chat.ochiq or dokon.ochiq):
                f = oldinga(kam['yaw'])
                r = Vec3(f.z, 0, -f.x)
                harakat = f * (held_keys['w'] - held_keys['s']) + r * (held_keys['d'] - held_keys['a'])
            if harakat.length() > 0.01:
                self.qolda = None
                harakat = harakat.normalized()
                tez = 9 if (held_keys['shift'] or held_keys['left shift']) else 4
                self.yur_qadam(harakat * tez * dt)
                if not kam['birinchi']:
                    self.rotation_y = burchak_lerp(self.rotation_y,
                                                   math.degrees(math.atan2(harakat.x, harakat.z)), dt * 12)
                self.holat = 'yugur' if tez == 9 else 'yur'
            else:
                self.holat = self.qolda or 'tur'
            if kam['birinchi'] or kam['tortilyapti']:
                # sichqoncha bilan burilganda odam ham chapga/o'ngga buriladi
                self.rotation_y = burchak_lerp(self.rotation_y, kam['yaw'], dt * 15)
        if not self.yerda and (self.joriy is None or self.joriy['nom'] in ('sakra', 'yur', 'yugur', 'orqaga')):
            self.holat = 'havo'
        self.jonlantir(dt)


# ---------------- Shahardagi o'z-o'zidan yuradigan odamlar ----------------
class Yolovchi(Odam):
    def __init__(self):
        super().__init__(kiyim=rang(random.randint(40, 240), random.randint(40, 240), random.randint(40, 240)),
                         shim=random.choice([rang(30, 50, 110), rang(40, 40, 40), rang(110, 90, 60)]),
                         soch=random.choice([rang(40, 25, 15), rang(20, 20, 20), rang(150, 100, 50)]))
        self.i, self.j = random.randrange(len(YOLLAR)), random.randrange(len(YOLLAR))
        self.off = random.choice((-2.4, 2.4))
        self.position = Vec3(YOLLAR[self.i] + self.off, 0, YOLLAR[self.j] + self.off)
        self.maqsad, self.kut = None, random.uniform(0, 3)
        self.salom_t, self.salomlashdi = 0, False
        self.tez = random.uniform(1.8, 2.6)

    def update(self):
        dt = time.dt
        mas = distance_xz(self.position, oyinchi.position)
        if mas < 3.5 and not self.salomlashdi and not oyinchi.mashina:
            self.salomlashdi, self.salom_t = True, 2
        if mas > 8:
            self.salomlashdi = False
        if self.salom_t > 0:
            self.salom_t -= dt
            self.holat = 'salom'
            d = oyinchi.position - self.position
            self.rotation_y = burchak_lerp(self.rotation_y, math.degrees(math.atan2(d.x, d.z)), dt * 8)
        elif self.maqsad is None:
            self.holat = 'tur'
            self.kut -= dt
            if self.kut <= 0:
                v = [(self.i + a, self.j + b) for a, b in ((1, 0), (-1, 0), (0, 1), (0, -1))
                     if 0 <= self.i + a < len(YOLLAR) and 0 <= self.j + b < len(YOLLAR)]
                self.i, self.j = random.choice(v)
                self.maqsad = Vec3(YOLLAR[self.i] + self.off, 0, YOLLAR[self.j] + self.off)
        else:
            d = self.maqsad - self.position
            d.y = 0
            if d.length() < 0.2:
                self.maqsad, self.kut = None, random.uniform(0.5, 3)
            else:
                self.position += d.normalized() * self.tez * dt
                self.rotation_y = burchak_lerp(self.rotation_y, math.degrees(math.atan2(d.x, d.z)), dt * 8)
                self.holat = 'yur'
        self.jonlantir(dt)


# ---------------- Mashina (o'zi yuradi yoki siz haydaysiz) ----------------
class Mashina(Entity):
    def __init__(self, park=False, joy=None, burchak=0, c=None):
        super().__init__()
        c = c or random.choice([rang(200, 30, 30), rang(30, 90, 200), rang(240, 240, 240),
                                rang(250, 200, 40), rang(30, 30, 30)])
        kub(parent=self, scale=(1.8, 0.7, 3.8), y=0.6, color=c)
        kub(parent=self, scale=(1.6, 0.6, 2.0), position=(0, 1.25, -0.2), color=rang(60, 80, 100))
        for wx in (-0.85, 0.85):
            for wz in (-1.2, 1.2):
                kub(parent=self, scale=(0.3, 0.6, 0.6), position=(wx, 0.3, wz), color=color.black)
            kub(parent=self, scale=(0.4, 0.2, 0.05), position=(wx * 0.7, 0.7, 1.91), color=rang(255, 250, 200))
        self.park, self.boshqaruv, self.v = park, False, 0
        if joy is not None:
            self.position, self.rotation_y = joy, burchak
            self.yon = oldinga(burchak)
        else:
            yol, tomon = random.choice(YOLLAR), random.choice((1, -1))
            if random.random() < 0.5:
                self.yon = Vec3(tomon, 0, 0)
                self.position = Vec3(random.uniform(-60, 60), 0, yol - 1.3 * tomon)
            else:
                self.yon = Vec3(0, 0, tomon)
                self.position = Vec3(yol + 1.3 * tomon, 0, random.uniform(-60, 60))
            self.rotation_y = math.degrees(math.atan2(self.yon.x, self.yon.z))
        self.tez = random.uniform(6, 11)

    def haydash(self, dt):
        bosildi = not (chat.ochiq or dokon.ochiq)
        gaz = (held_keys['w'] - held_keys['s']) if bosildi else 0
        rul = (held_keys['d'] - held_keys['a']) if bosildi else 0
        maks = 38 if 'turbo' in dokon.bor else 22
        self.v += gaz * 14 * dt
        if gaz == 0:
            self.v -= self.v * 1.2 * dt
        if bosildi and held_keys['space']:
            self.v -= self.v * 4 * dt
        self.v = clamp(self.v, -8, maks)
        self.rotation_y += rul * 80 * dt * clamp(self.v / 6, -1, 1)
        yangi = self.position + oldinga(self.rotation_y) * self.v * dt
        if toqnash(yangi.x, yangi.z, 1.3):
            self.v *= -0.3  # urilib orqaga qaytadi
        else:
            self.position = yangi

    def update(self):
        if self.boshqaruv:
            return self.haydash(time.dt)
        if self.park:
            return
        if distance_xz(self.position + self.yon * 3, oyinchi.position) < 2.2:
            return
        self.position += self.yon * self.tez * time.dt
        if abs(self.x) > 68:
            self.x = -math.copysign(68, self.x)
        if abs(self.z) > 68:
            self.z = -math.copysign(68, self.z)


class Tanga(Entity):
    def __init__(self, joy):
        super().__init__(position=joy)
        kub(parent=self, model='sphere', scale=(0.7, 0.7, 0.15), color=rang(255, 205, 40))

    def update(self):
        global pul
        self.rotation_y += 150 * time.dt
        if distance_xz(self.position, oyinchi.position) < 1.6:
            pul += 10
            chat.yoz(f"+10 tanga! Jami: {pul}")
            self.enabled = False


def mashinaga_chiq(m):
    oyinchi.mashina = m
    m.boshqaruv, m.park = True, False
    oyinchi.visible = False
    oyinchi.navbat.clear()
    oyinchi.joriy = oyinchi.qolda = None
    chat.yoz("Mashinadasiz! W/S - gaz, A/D - rul, E - tushish")


def mashinadan_tush():
    m = oyinchi.mashina
    f = oldinga(m.rotation_y)
    chap = Vec3(-f.z, 0, f.x)
    joy = m.position + Vec3(0, 0, 0)
    for p in (m.position + chap * 2.2, m.position - chap * 2.2, m.position - f * 3.5):
        if not toqnash(p.x, p.z):
            joy = p
            break
    m.boshqaruv, m.park, m.v = False, True, 0
    oyinchi.mashina = None
    oyinchi.visible = True
    oyinchi.position = Vec3(joy.x, 0, joy.z)


def yaqin_mashina():
    eng, d = None, 3.5
    for m in mashinalar:
        dd = distance_xz(m.position, oyinchi.position)
        if dd < d:
            eng, d = m, dd
    return eng


# ---------------- Do'kon ----------------
class Dokon:
    MOLLAR = [('shlyapa', "Shlyapa", 30), ('kozoynak', "Ko'zoynak", 20), ('ryukzak', "Ryukzak", 40),
              ('toj', "Oltin toj", 100), ('kiyim', "Yangi kiyim (tasodifiy rang)", 15),
              ('turbo', "Turbo mashina (tezroq)", 120)]

    def __init__(self):
        self.ochiq, self.bor = False, set()
        self.root = Entity(parent=camera.ui, enabled=False)
        Entity(parent=self.root, model='quad', scale=(.75, .8), color=color.Color(.08, .08, .12, .93), z=.1)
        Text("DO'KON", parent=self.root, y=.35, origin=(0, 0), scale=2.2)
        self.xabar = Text('', parent=self.root, y=.28, origin=(0, 0))
        self.tugmalar = {}
        for i, (k, nom, narx) in enumerate(self.MOLLAR):
            b = Button(parent=self.root, text=nom, scale=(.65, .065), y=.19 - i * .08, color=rang(50, 90, 140))
            b.on_click = lambda k=k: self.bos(k)
            self.tugmalar[k] = b
        yop = Button(parent=self.root, text="Yopish (E)", scale=(.3, .06), y=-.33, color=rang(160, 50, 50))
        yop.on_click = self.yop

    def och(self):
        self.ochiq = True
        self.root.enabled = True
        self.xabar.text = f"Pulingiz: {pul} tanga"
        self.yangila()

    def yop(self):
        self.ochiq = False
        self.root.enabled = False

    def yangila(self):
        for k, nom, narx in self.MOLLAR:
            if k in self.bor and k != 'turbo':
                holat = 'kiyilgan' if oyinchi.aks[k].visible else 'yechilgan'
                matn = f"{nom} - bor ({holat}), bosing"
            elif k in self.bor:
                matn = f"{nom} - bor"
            else:
                matn = f"{nom} - {narx} tanga"
            self.tugmalar[k].text = matn

    def bos(self, k):
        global pul
        narx = next(n for kk, _, n in self.MOLLAR if kk == k)
        if k in self.bor and k != 'kiyim':
            if k != 'turbo':
                e = oyinchi.aks[k]
                e.visible = not e.visible
        elif pul < narx:
            self.xabar.text = f"Pul yetmaydi! Sizda {pul} tanga. Ko'chadan tanga yig'ing."
            return
        else:
            pul -= narx
            if k == 'kiyim':
                oyinchi.kiyim_almashtir(rang(random.randint(30, 250), random.randint(30, 250), random.randint(30, 250)))
            else:
                self.bor.add(k)
                if k != 'turbo':
                    oyinchi.aksessuar_qosh(k)
            chat.yoz(f"Sotib olindi: {k}")
        self.xabar.text = f"Pulingiz: {pul} tanga"
        self.yangila()


# ---------------- Chat ----------------
class Chat:
    def __init__(self):
        self.ochiq, self.matn, self.qatorlar, self._oxirgi = False, '', [], None
        bl = window.bottom_left
        Entity(parent=camera.ui, model='quad', origin=(-.5, -.5), position=(bl.x + .01, -.49),
               scale=(.8, .38), color=color.Color(0, 0, 0, .5))
        self.log = Text('', position=(bl.x + .03, -.13), origin=(-.5, .5), scale=.85, z=-.1)
        self.kirish = Text('', position=(bl.x + .03, -.455), origin=(-.5, 0), scale=.95, z=-.1)

    def yoz(self, m):
        self.qatorlar = (self.qatorlar + [m])[-8:]
        self.log.text = '\n'.join(self.qatorlar)

    def chiz(self):
        if self.ochiq:
            s = '> ' + self.matn + ('|' if int(time.time() * 2) % 2 else ' ')
        else:
            s = "Enter yoki T bosing - chatga yozish"
        if s != self._oxirgi:
            self._oxirgi = s
            self.kirish.text = s


AMALLAR = {'sakra': 'sakra', 'sakrash': 'sakra', 'yur': 'yur', 'yurish': 'yur', 'yugur': 'yugur',
           'yugurish': 'yugur', 'orqaga': 'orqaga', 'yot': 'yot', 'yotish': 'yot', 'otir': 'otir',
           'otirish': 'otir', 'aylan': 'aylan', 'chapga': 'chapga', 'chap': 'chapga', 'ongga': 'ongga',
           'ong': 'ongga', 'salom': 'salom', 'raqs': 'raqs', 'raqsga': 'raqs'}
MASOFA = {'yur': 3, 'yugur': 6, 'orqaga': 2}


def tozala(s):
    s = s.lower()
    for b in "'`‘’ʻʼ":
        s = s.replace(b, '')
    return s


def buyruq_bajar(matn):
    for q in re.split(r',|;|\bva\b', tozala(matn)):
        if q.strip():
            bitta_buyruq(q.strip())


def bitta_buyruq(q):
    son, sozlar = None, []
    for s in q.split():
        if s.isdigit():
            son = int(s)
        else:
            sozlar.append(s)
    if not sozlar:
        return
    soz = sozlar[0]
    if soz in ('shahar', 'shaharga'):
        if son and 1 <= son <= len(SHAHARLAR):
            return shahar_almashtir(son - 1)
        if len(sozlar) > 1:
            for i, s in enumerate(SHAHARLAR):
                if tozala(s['nom']).startswith(sozlar[1]):
                    return shahar_almashtir(i)
        return chat.yoz("Shahar topilmadi. 'shaharlar' deb yozing.")
    if soz == 'shaharlar':
        nomlar = [f"{i + 1}-{s['nom']}" for i, s in enumerate(SHAHARLAR)]
        chat.yoz(', '.join(nomlar[:4]))
        return chat.yoz(', '.join(nomlar[4:]))
    if soz == 'pul':
        return chat.yoz(f"Sizda {pul} tanga bor.")
    if soz in ('dokon', 'magazin'):
        return chat.yoz("Do'kon boshlang'ich joy yonida (sariq yozuvli bino).")
    if soz in ('yordam', 'help'):
        for m in ("Buyruqlar (oxiriga son yozing, mas: sakra 3):",
                  "sakra, yur, yugur, orqaga, yot, otir, aylan",
                  "chapga, ongga, salom, raqs, toxta, pul",
                  "shahar 2 / shahar buxoro, shaharlar",
                  "E - do'kon/mashina, V - 1-shaxs kamera"):
            chat.yoz(m)
        return
    if soz in ('toxta', 'stop', 'tur'):
        oyinchi.navbat.clear()
        oyinchi.joriy, oyinchi.qolda = None, None
        return chat.yoz("To'xtadi.")
    if soz in AMALLAR:
        if oyinchi.mashina:
            return chat.yoz("Avval mashinadan tushing (E).")
        nom = AMALLAR[soz]
        son = max(1, min(son or 1, 30))
        for _ in range(son):
            a = {'nom': nom}
            if nom in MASOFA:
                a['masofa'] = MASOFA[nom]
            oyinchi.navbat.append(a)
        return chat.yoz(f"Bajarilmoqda: {nom} x{son}")
    chat.yoz(f"Tushunmadim: '{q}'. 'yordam' deb yozing.")


def shahar_almashtir(i):
    if oyinchi.mashina:
        oyinchi.mashina = None
        oyinchi.visible = True
    shahar_qur(i)
    oyinchi.position = Vec3(0, 0, 0)
    oyinchi.navbat.clear()
    oyinchi.joriy = None
    chat.yoz(f"Siz endi {SHAHARLAR[i]['nom']} shahridasiz!")


# ---------------- Kamera ----------------
kam = dict(yaw=0, pitch=20, masofa=9, birinchi=False, tortilyapti=False)


def kamera_yangila():
    dt = time.dt
    m = oyinchi.mashina
    kam['tortilyapti'] = (mouse.left or mouse.right) and not (chat.ochiq or dokon.ochiq)
    if kam['tortilyapti']:
        kam['yaw'] += mouse.velocity[0] * 300
        kam['pitch'] -= mouse.velocity[1] * 200
    elif m:
        kam['yaw'] = burchak_lerp(kam['yaw'], m.rotation_y, dt * 3)
    if not (chat.ochiq or dokon.ochiq):
        kam['yaw'] += (held_keys['right arrow'] - held_keys['left arrow']) * 90 * dt
    kam['pitch'] = clamp(kam['pitch'], -70 if kam['birinchi'] else 5, 70)
    oyinchi.bosh.visible = not kam['birinchi']

    if kam['birinchi']:  # 1-shaxs (ko'z bilan ko'rish)
        if m:
            camera.position = m.position + Vec3(0, 1.5, 0) - oldinga(m.rotation_y) * 0.3
        else:
            camera.position = oyinchi.bosh.world_position + oldinga(kam['yaw']) * 0.25
        camera.rotation = Vec3(kam['pitch'], kam['yaw'], 0)
        return
    asos = (m.position + Vec3(0, 1.2, 0)) if m else (oyinchi.position + Vec3(0, 1.6, 0))
    d = kam['masofa'] + (5 if m else 0)
    y, p = math.radians(kam['yaw']), math.radians(kam['pitch'])
    ofset = Vec3(-math.sin(y) * math.cos(p), math.sin(p), -math.cos(y) * math.cos(p)) * d
    camera.position = lerp(camera.position, asos + ofset, min(1, dt * 10))
    camera.look_at(asos)


# ---------------- Klaviatura ----------------
def input(key):
    if chat.ochiq:
        if key.endswith(' hold'):
            key = key[:-5]
        if key.startswith('shift+'):
            key = key[6:]
        if key == 'enter':
            if chat.matn.strip():
                chat.yoz('Siz: ' + chat.matn)
                buyruq_bajar(chat.matn)
            chat.matn, chat.ochiq = '', False
        elif key == 'escape':
            chat.matn, chat.ochiq = '', False
        elif key == 'backspace':
            chat.matn = chat.matn[:-1]
        elif key == 'space':
            chat.matn += ' '
        elif len(key) == 1 and len(chat.matn) < 50:
            chat.matn += key
        return
    if dokon.ochiq:
        if key in ('e', 'escape'):
            dokon.yop()
        return
    if key == 'e':
        if oyinchi.mashina:
            mashinadan_tush()
        elif yaqin_mashina():
            mashinaga_chiq(yaqin_mashina())
        elif distance_xz(oyinchi.position, DOKON_ESHIK) < 3.5:
            dokon.och()
    elif key == 'v':
        kam['birinchi'] = not kam['birinchi']
        kam['pitch'] = 5 if kam['birinchi'] else 20
    elif key in ('enter', 't'):
        chat.ochiq = True
    elif key == 'tab':
        shahar_almashtir((joriy_shahar + 1) % len(SHAHARLAR))
    elif key.isdigit() and 1 <= int(key) <= len(SHAHARLAR):
        shahar_almashtir(int(key) - 1)
    elif key == 'scroll up':
        kam['masofa'] = max(4, kam['masofa'] - 1)
    elif key == 'scroll down':
        kam['masofa'] = min(20, kam['masofa'] + 1)
    elif oyinchi.mashina:
        return
    elif key == 'space' and oyinchi.yerda and oyinchi.joriy is None:
        oyinchi.vy, oyinchi.yerda, oyinchi.qolda = 9, False, None
    elif key == 'c':
        oyinchi.qolda = None if oyinchi.qolda == 'otir' else 'otir'
    elif key == 'z':
        oyinchi.qolda = None if oyinchi.qolda == 'yot' else 'yot'
    elif key == 'f':
        oyinchi.navbat.append({'nom': 'salom'})
    elif key == 'r':
        oyinchi.navbat.append({'nom': 'raqs'})


_oxirgi = {}


def matn_qoy(t, s):
    if _oxirgi.get(id(t)) != s:
        _oxirgi[id(t)] = s
        t.text = s


def update():
    kamera_yangila()
    chat.chiz()
    n = len(oyinchi.navbat) + (1 if oyinchi.joriy else 0)
    s = f"Shahar: {SHAHARLAR[joriy_shahar]['nom']}  |  Pul: {pul} tanga  |  Navbatda: {n}"
    if oyinchi.mashina:
        s += f"  |  Tezlik: {abs(oyinchi.mashina.v) * 3.6:.0f} km/soat"
    matn_qoy(info, s)
    if dokon.ochiq or chat.ochiq:
        h = ''
    elif oyinchi.mashina:
        h = "W/S - gaz/orqaga,  A/D - rul,  Space - tormoz,  E - tushish"
    elif yaqin_mashina():
        h = "E - mashinaga o'tirish"
    elif distance_xz(oyinchi.position, DOKON_ESHIK) < 3.5:
        h = "E - do'konga kirish"
    else:
        h = ''
    matn_qoy(maslahat, h)


# ---------------- Ishga tushirish ----------------
chat = Chat()
oyinchi = Oyinchi()
dokon = Dokon()
info = Text('', position=window.top_left + Vec2(.02, -.02), origin=(-.5, .5), scale=1.2)
maslahat = Text('', position=(0, -.25), origin=(0, 0), scale=1.4, color=rang(255, 230, 80))
Text("WASD - yurish,  Shift - yugurish\nSpace - sakrash,  C - o'tirish,  Z - yotish\n"
     "F - salom,  R - raqs\nSichqoncha (chap/o'ng tugma) - burilish\nStrelkalar - kamera,  G'ildirak - zoom\n"
     "V - 1-shaxs / 3-shaxs\nE - mashina / do'kon\n1-8 yoki Tab - shahar\nEnter / T - chat",
     position=window.top_right + Vec2(-.02, -.02), origin=(.5, .5), scale=.8)
shahar_qur(0)
chat.yoz("Salom! Buyruqlar uchun 'yordam' deb yozing.")
chat.yoz("Tanga yig'ing va do'kondan narsa oling!")
app.run()
