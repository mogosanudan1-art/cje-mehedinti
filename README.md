import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { motion } from "framer-motion";

export default function CJEMehedinti() {
  return (
    <div className="min-h-screen bg-gradient-to-b from-blue-900 to-blue-700 text-white">
      {/* Header */}
      <header className="p-6 flex justify-between items-center">
        <h1 className="text-2xl font-bold">CJE Mehedinți</h1>
        <nav className="space-x-4 text-sm">
          <a href="#despre" className="hover:underline">Despre noi</a>
          <a href="#proiecte" className="hover:underline">Proiecte</a>
          <a href="#echipa" className="hover:underline">Echipă</a>
          <a href="#contact" className="hover:underline">Contact</a>
        </nav>
      </header>

      {/* Hero */}
      <motion.section
        initial={{ opacity: 0, y: 40 }}
        animate={{ opacity: 1, y: 0 }}
        transition={{ duration: 0.8 }}
        className="text-center py-20 px-6"
      >
        <h2 className="text-4xl font-extrabold mb-4">Vocea elevilor din Mehedinți</h2>
        <p className="max-w-2xl mx-auto text-lg opacity-90">
          Consiliul Județean al Elevilor Mehedinți reprezintă interesele elevilor
          și susține o educație modernă, echitabilă și participativă.
        </p>
        <Button className="mt-8 bg-white text-blue-900 hover:bg-gray-200">
          Află mai multe
        </Button>
      </motion.section>

      {/* Despre */}
      <section id="despre" className="bg-white text-blue-900 py-16 px-6">
        <h3 className="text-3xl font-bold text-center mb-10">Despre noi</h3>
        <p className="max-w-3xl mx-auto text-center text-lg">
          CJE Mehedinți este structura reprezentativă a elevilor la nivel județean,
          având rolul de a apăra drepturile elevilor, de a promova inițiative
          educaționale și de a facilita dialogul cu autoritățile.
        </p>
      </section>

      {/* Proiecte */}
      <section id="proiecte" className="py-16 px-6">
        <h3 className="text-3xl font-bold text-center mb-10">Proiecte</h3>
        <div className="grid md:grid-cols-3 gap-6 max-w-6xl mx-auto">
          {["Educație civică", "Leadership", "Voluntariat"].map((p) => (
            <Card key={p} className="rounded-2xl shadow-lg">
              <CardContent className="p-6 text-blue-900">
                <h4 className="font-semibold text-xl mb-2">{p}</h4>
                <p>
                  Proiect dedicat dezvoltării elevilor și implicării active în
                  comunitatea școlară.
                </p>
              </CardContent>
            </Card>
          ))}
        </div>
      </section>

      {/* Echipa */}
      <section id="echipa" className="bg-white text-blue-900 py-16 px-6">
        <h3 className="text-3xl font-bold text-center mb-10">Echipa CJE</h3>
        <p className="text-center max-w-2xl mx-auto">
          O echipă de elevi implicați, responsabili și dedicați reprezentării
          intereselor tuturor elevilor din județ.
        </p>
      </section>

      {/* Contact */}
      <section id="contact" className="py-16 px-6 text-center">
        <h3 className="text-3xl font-bold mb-6">Contact</h3>
        <p>Email: cje.mehedinti@email.ro</p>
        <p className="mt-2">Instagram / Facebook: @cje.mehedinti</p>
      </section>

      {/* Footer */}
      <footer className="bg-blue-950 text-center py-4 text-sm opacity-80">
        © {new Date().getFullYear()} Consiliul Județean al Elevilor Mehedinți
      </footer>
    </div>
  );
}
