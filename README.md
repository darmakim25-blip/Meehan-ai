# Meehan-ai
Mizan is an AI-powered platform that helps homeowners verify contractor claims and construction material prices. It analyzes quotations, contracts, and customer reviews, with expert support for complex cases. Through affordable subscription plans, Mizan offers transparency, financial protection, and peace of mind.
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { ShieldCheck, SearchCheck, Users, CreditCard } from "lucide-react";
import { motion } from "framer-motion";

export default function MizanWebsite() {
  return (
    <div className="min-h-screen bg-gray-50 text-gray-900">
      {/* Hero Section */}
      <section className="bg-white py-20 px-6 text-center">
        <motion.h1 
          initial={{ opacity: 0, y: 20 }} 
          animate={{ opacity: 1, y: 0 }} 
          className="text-4xl md:text-5xl font-bold mb-6"
        >
          Mizan – Build With Confidence
        </motion.h1>
        <p className="max-w-2xl mx-auto text-lg text-gray-600 mb-8">
          An AI-powered platform that helps homeowners verify contractor claims, 
          material prices, and quotations before making payments.
        </p>
        <Button className="rounded-2xl px-8 py-6 text-lg">Get Started</Button>
      </section>

      {/* Features */}
      <section className="py-16 px-6 grid md:grid-cols-4 gap-6 max-w-6xl mx-auto">
        <Card className="rounded-2xl shadow-sm">
          <CardContent className="p-6 text-center">
            <SearchCheck className="mx-auto mb-4" />
            <h3 className="font-semibold text-lg mb-2">Price Verification</h3>
            <p className="text-gray-600">Compare material prices with real market data.</p>
          </CardContent>
        </Card>
        <Card className="rounded-2xl shadow-sm">
          <CardContent className="p-6 text-center">
            <ShieldCheck className="mx-auto mb-4" />
            <h3 className="font-semibold text-lg mb-2">Contract Analysis</h3>
            <p className="text-gray-600">AI reviews contracts and quotations for hidden risks.</p>
          </CardContent>
        </Card>
        <Card className="rounded-2xl shadow-sm">
          <CardContent className="p-6 text-center">
            <Users className="mx-auto mb-4" />
            <h3 className="font-semibold text-lg mb-2">Trusted Reviews</h3>
            <p className="text-gray-600">Real customer feedback to assess contractor reliability.</p>
          </CardContent>
        </Card>
        <Card className="rounded-2xl shadow-sm">
          <CardContent className="p-6 text-center">
            <CreditCard className="mx-auto mb-4" />
            <h3 className="font-semibold text-lg mb-2">Expert Support</h3>
            <p className="text-gray-600">Construction experts review complex cases for accuracy.</p>
          </CardContent>
        </Card>
      </section>

      {/* Pricing */}
      <section className="bg-white py-20 px-6">
        <h2 className="text-3xl font-bold text-center mb-12">Simple Pricing</h2>
        <div className="grid md:grid-cols-3 gap-6 max-w-5xl mx-auto">
          {[
            { name: "Basic", price: "$9/mo", desc: "Price checks & basic AI review" },
            { name: "Pro", price: "$29/mo", desc: "Full AI analysis & reviews" },
            { name: "Premium", price: "$59/mo", desc: "Expert reviews & dispute support" },
          ].map((plan) => (
            <Card key={plan.name} className="rounded-2xl shadow-md">
              <CardContent className="p-8 text-center">
                <h3 className="text-xl font-semibold mb-2">{plan.name}</h3>
                <p className="text-3xl font-bold mb-4">{plan.price}</p>
                <p className="text-gray-600 mb-6">{plan.desc}</p>
                <Button className="rounded-xl">Choose Plan</Button>
              </CardContent>
            </Card>
          ))}
        </div>
      </section>

      {/* Footer */}
      <footer className="py-6 text-center text-gray-500">
        © 2025 Mizan. Transparency. Protection. Peace of mind.
      </footer>
    </div>
  );
}
