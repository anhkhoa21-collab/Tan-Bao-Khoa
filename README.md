import { useEffect, useRef, useState } from "react";
import { Link } from "react-router-dom";
import { motion, useInView } from "framer-motion";
import { Droplets, Filter, Wrench, Compass, FlaskConical, HardHat, Building2, Home, Hotel, Users, Star, ArrowRight, Phone } from "lucide-react";
import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";
import { useI18n } from "@/lib/i18n";
import heroImg from "@/assets/hero-pool.jpg";

const fadeUp = {
  hidden: { opacity: 0, y: 30 },
  visible: { opacity: 1, y: 0, transition: { duration: 0.6 } },
};

const stagger = {
  visible: { transition: { staggerChildren: 0.15 } },
};

// Counter animation hook
const useCounter = (end: number, duration = 2000) => {
  const [count, setCount] = useState(0);
  const ref = useRef<HTMLDivElement>(null);
  const inView = useInView(ref, { once: true });

  useEffect(() => {
    if (!inView) return;
    let start = 0;
    const step = end / (duration / 16);
    const timer = setInterval(() => {
      start += step;
      if (start >= end) {
        setCount(end);
        clearInterval(timer);
      } else {
        setCount(Math.floor(start));
      }
    }, 16);
    return () => clearInterval(timer);
  }, [inView, end, duration]);

  return { count, ref };
};

const StatItem = ({ value, suffix = "", label }: { value: number; suffix?: string; label: string }) => {
  const { count, ref } = useCounter(value);
  return (
    <div ref={ref} className="text-center">
      <div className="text-4xl md:text-5xl font-bold font-heading text-secondary">
        {count}{suffix}
      </div>
      <p className="mt-2 text-sm text-muted-foreground font-medium">{label}</p>
    </div>
  );
};

const Index = () => {
  const { t } = useI18n();

  const products = [
    { icon: FlaskConical, title: t("products.chemicals"), desc: t("products.chemicals.desc"), color: "text-blue-500" },
    { icon: Filter, title: t("products.equipment"), desc: t("products.equipment.desc"), color: "text-cyan-600" },
    { icon: Wrench, title: t("products.accessories"), desc: t("products.accessories.desc"), color: "text-amber-500" },
  ];

  const services = [
    { icon: Compass, title: t("services.consulting"), desc: t("services.consulting.desc") },
    { icon: Droplets, title: t("services.equipment_consulting"), desc: t("services.equipment_consulting.desc") },
    { icon: HardHat, title: t("services.construction"), desc: t("services.construction.desc") },
  ];

  const clients = [
    { icon: Hotel, label: t("clients.resort") },
    { icon: Home, label: t("clients.villa") },
    { icon: Building2, label: t("clients.apartment") },
    { icon: Users, label: t("clients.contractor") },
  ];

  const testimonials = [
    { name: "Nguyễn Văn A", role: "Quản lý Resort", text: "Tân Bảo Khoa đã giúp chúng tôi xây dựng hệ thống hồ bơi hoàn hảo. Dịch vụ chuyên nghiệp và tận tâm.", rating: 5 },
    { name: "Trần Thị B", role: "Chủ biệt thự", text: "Hóa chất và thiết bị chất lượng cao, đội ngũ tư vấn rất nhiệt tình. Rất hài lòng!", rating: 5 },
    { name: "Lê Văn C", role: "Nhà thầu xây dựng", text: "Đối tác tin cậy trong nhiều dự án. Sản phẩm đa dạng, giá cả cạnh tranh.", rating: 5 },
  ];

  return (
    <>
      {/* Hero */}
      <section className="relative h-[90vh] min-h-[600px] flex items-center overflow-hidden">
        <div className="absolute inset-0">
          <img src={heroImg} alt="Luxury pool" className="w-full h-full object-cover" />
          <div className="absolute inset-0 bg-gradient-to-r from-primary/90 via-primary/60 to-transparent" />
        </div>
        <div className="relative container mx-auto px-4">
          <motion.div
            initial="hidden"
            animate="visible"
            variants={stagger}
            className="max-w-2xl"
          >
            <motion.h1
              variants={fadeUp}
              className="text-4xl md:text-5xl lg:text-6xl font-bold font-heading text-white leading-tight"
            >
              {t("hero.title")}
            </motion.h1>
            <motion.p variants={fadeUp} className="mt-4 text-lg text-white/80 max-w-lg">
              {t("hero.subtitle")}
            </motion.p>
            <motion.div variants={fadeUp} className="mt-8 flex flex-wrap gap-4">
              <Link to="/contact">
                <Button size="lg" className="bg-secondary hover:bg-secondary/90 text-secondary-foreground font-heading rounded-full px-8 text-base">
                  {t("hero.cta1")}
                </Button>
              </Link>
              <Link to="/contact">
                <Button size="lg" variant="outline" className="border-white text-white hover:bg-white/10 font-heading rounded-full px-8 text-base">
                  {t("hero.cta2")}
                </Button>
              </Link>
            </motion.div>
          </motion.div>
        </div>
      </section>

      {/* Stats */}
      <section className="py-16 bg-muted">
        <div className="container mx-auto px-4">
          <div className="grid grid-cols-2 md:grid-cols-4 gap-8">
            <StatItem value={200} suffix="+" label={t("stats.projects")} />
            <StatItem value={10} suffix="+" label={t("stats.years")} />
            <StatItem value={500} suffix="+" label={t("stats.clients")} />
            <StatItem value={99} suffix="%" label={t("stats.satisfaction")} />
          </div>
        </div>
      </section>

      {/* Products */}
      <section className="py-20">
        <div className="container mx-auto px-4">
          <motion.div initial="hidden" whileInView="visible" viewport={{ once: true }} variants={stagger} className="text-center mb-12">
            <motion.h2 variants={fadeUp} className="text-3xl md:text-4xl font-bold font-heading text-foreground">
              {t("products.title")}
            </motion.h2>
            <motion.p variants={fadeUp} className="mt-3 text-muted-foreground max-w-2xl mx-auto">
              {t("products.subtitle")}
            </motion.p>
          </motion.div>
          <motion.div initial="hidden" whileInView="visible" viewport={{ once: true }} variants={stagger} className="grid md:grid-cols-3 gap-8">
            {products.map((p) => (
              <motion.div key={p.title} variants={fadeUp}>
                <Card className="group h-full hover:shadow-xl transition-all duration-300 hover:-translate-y-1 border-0 shadow-md">
                  <CardContent className="p-8 text-center">
                    <div className="w-16 h-16 rounded-2xl bg-secondary/10 flex items-center justify-center mx-auto mb-5 group-hover:bg-secondary/20 transition-colors">
                      <p.icon className={`h-8 w-8 ${p.color}`} />
                    </div>
                    <h3 className="text-xl font-semibold font-heading mb-3">{p.title}</h3>
                    <p className="text-muted-foreground text-sm leading-relaxed">{p.desc}</p>
                  </CardContent>
                </Card>
              </motion.div>
            ))}
          </motion.div>
          <div className="text-center mt-10">
            <Link to="/products">
              <Button variant="outline" className="rounded-full font-heading gap-2">
                {t("products.viewAll")} <ArrowRight className="h-4 w-4" />
              </Button>
            </Link>
          </div>
        </div>
      </section>

      {/* Services */}
      <section className="py-20 bg-muted">
        <div className="container mx-auto px-4">
          <motion.div initial="hidden" whileInView="visible" viewport={{ once: true }} variants={stagger} className="text-center mb-12">
            <motion.h2 variants={fadeUp} className="text-3xl md:text-4xl font-bold font-heading">
              {t("services.title")}
            </motion.h2>
            <motion.p variants={fadeUp} className="mt-3 text-muted-foreground max-w-2xl mx-auto">
              {t("services.subtitle")}
            </motion.p>
          </motion.div>
          <motion.div initial="hidden" whileInView="visible" viewport={{ once: true }} variants={stagger} className="grid md:grid-cols-3 gap-8">
            {services.map((s) => (
              <motion.div key={s.title} variants={fadeUp}>
                <Card className="h-full hover:shadow-xl transition-all duration-300 hover:-translate-y-1 border-0 shadow-md bg-background">
                  <CardContent className="p-8">
                    <div className="w-14 h-14 rounded-xl bg-primary flex items-center justify-center mb-5">
                      <s.icon className="h-7 w-7 text-primary-foreground" />
                    </div>
                    <h3 className="text-xl font-semibold font-heading mb-3">{s.title}</h3>
                    <p className="text-muted-foreground text-sm leading-relaxed mb-4">{s.desc}</p>
                    <Link to="/services" className="text-secondary text-sm font-medium hover:underline inline-flex items-center gap-1">
                      {t("services.learnMore")} <ArrowRight className="h-3.5 w-3.5" />
                    </Link>
                  </CardContent>
                </Card>
              </motion.div>
            ))}
          </motion.div>
        </div>
      </section>

      {/* Clients */}
      <section className="py-20">
        <div className="container mx-auto px-4">
          <motion.h2 initial="hidden" whileInView="visible" viewport={{ once: true }} variants={fadeUp} className="text-3xl md:text-4xl font-bold font-heading text-center mb-12">
            {t("clients.title")}
          </motion.h2>
          <motion.div initial="hidden" whileInView="visible" viewport={{ once: true }} variants={stagger} className="grid grid-cols-2 md:grid-cols-4 gap-6">
            {clients.map((c) => (
              <motion.div key={c.label} variants={fadeUp} className="text-center group">
                <div className="w-20 h-20 rounded-full bg-muted flex items-center justify-center mx-auto mb-3 group-hover:bg-secondary/10 transition-colors">
                  <c.icon className="h-10 w-10 text-primary group-hover:text-secondary transition-colors" />
                </div>
                <p className="font-heading font-medium text-sm">{c.label}</p>
              </motion.div>
            ))}
          </motion.div>
        </div>
      </section>

      {/* Testimonials */}
      <section className="py-20 bg-muted">
        <div className="container mx-auto px-4">
          <motion.h2 initial="hidden" whileInView="visible" viewport={{ once: true }} variants={fadeUp} className="text-3xl md:text-4xl font-bold font-heading text-center mb-12">
            {t("testimonials.title")}
          </motion.h2>
          <motion.div initial="hidden" whileInView="visible" viewport={{ once: true }} variants={stagger} className="grid md:grid-cols-3 gap-8">
            {testimonials.map((item) => (
              <motion.div key={item.name} variants={fadeUp}>
                <Card className="h-full border-0 shadow-md bg-background">
                  <CardContent className="p-8">
                    <div className="flex gap-1 mb-4">
                      {Array.from({ length: item.rating }).map((_, i) => (
                        <Star key={i} className="h-4 w-4 fill-accent text-accent" />
                      ))}
                    </div>
                    <p className="text-muted-foreground text-sm leading-relaxed mb-5 italic">"{item.text}"</p>
                    <div>
                      <p className="font-heading font-semibold text-sm">{item.name}</p>
                      <p className="text-xs text-muted-foreground">{item.role}</p>
                    </div>
                  </CardContent>
                </Card>
              </motion.div>
            ))}
          </motion.div>
        </div>
      </section>

      {/* CTA */}
      <section className="py-20 bg-primary relative overflow-hidden">
        <div className="absolute inset-0 opacity-10">
          <div className="absolute top-0 left-0 w-96 h-96 rounded-full bg-secondary blur-3xl -translate-x-1/2 -translate-y-1/2" />
          <div className="absolute bottom-0 right-0 w-96 h-96 rounded-full bg-secondary blur-3xl translate-x-1/2 translate-y-1/2" />
        </div>
        <div className="container mx-auto px-4 relative text-center">
          <motion.div initial="hidden" whileInView="visible" viewport={{ once: true }} variants={stagger}>
            <motion.h2 variants={fadeUp} className="text-3xl md:text-4xl font-bold font-heading text-primary-foreground">
              {t("cta.title")}
            </motion.h2>
            <motion.p variants={fadeUp} className="mt-4 text-primary-foreground/70 max-w-xl mx-auto">
              {t("cta.subtitle")}
            </motion.p>
            <motion.div variants={fadeUp} className="mt-8 flex flex-wrap justify-center gap-4">
              <Link to="/contact">
                <Button size="lg" className="bg-secondary hover:bg-secondary/90 text-secondary-foreground font-heading rounded-full px-8 text-base">
                  {t("cta.button")}
                </Button>
              </Link>
              <a href="tel:0909123456">
                <Button size="lg" variant="outline" className="border-primary-foreground/30 text-primary-foreground hover:bg-primary-foreground/10 font-heading rounded-full px-8 text-base gap-2">
                  <Phone className="h-4 w-4" /> {t("cta.phone")}
                </Button>
              </a>
            </motion.div>
          </motion.div>
        </div>
      </section>
    </>
  );
};

export default Index;
