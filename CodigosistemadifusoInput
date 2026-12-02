import numpy as np
import skfuzzy as fuzz
from skfuzzy import control as ctrl

ph = ctrl.Antecedent(np.arange(0, 14.001, 0.01), "ph")
accion_ph = ctrl.Consequent(np.arange(-3, 3.001, 0.01), "accion_ph",
                            defuzzify_method="centroid")

ph["muy_bajo"] = fuzz.trapmf(ph.universe, [0, 0, 4.25, 4.5])
ph["bajo"]     = fuzz.trapmf(ph.universe, [4.25, 4.5, 5.5, 5.75])
ph["normal"]   = fuzz.trapmf(ph.universe, [5.6, 5.75, 6.05, 6.2])
ph["alto"]     = fuzz.trapmf(ph.universe, [6.2, 6.5, 7.5, 7.75])
ph["muy_alto"] = fuzz.trapmf(ph.universe, [7.5, 7.75, 14, 14])

accion_ph["acido"]      = fuzz.trapmf(accion_ph.universe, [-3, -3, -2.75, -2.25])
accion_ph["poco_acido"] = fuzz.trimf(accion_ph.universe, [-2, -1, 0])
accion_ph["neutro"]     = fuzz.trimf(accion_ph.universe, [-0.5, 0, 0.5])
accion_ph["poca_base"]  = fuzz.trimf(accion_ph.universe, [0, 1, 2])
accion_ph["base"]       = fuzz.trapmf(accion_ph.universe, [2.25, 2.75, 3, 3])

reglas_ph = [
    ctrl.Rule(ph["muy_bajo"], accion_ph["base"]),        # pH muy bajo -> agregar base
    ctrl.Rule(ph["bajo"],     accion_ph["poca_base"]),   # pH bajo -> poca base
    ctrl.Rule(ph["normal"],   accion_ph["neutro"]),      # pH normal -> neutro
    ctrl.Rule(ph["alto"],     accion_ph["poco_acido"]),  # pH alto -> poco ácido
    ctrl.Rule(ph["muy_alto"], accion_ph["acido"]),       # pH muy alto -> agregar ácido
]
control_ph = ctrl.ControlSystemSimulation(ctrl.ControlSystem(reglas_ph))


ce = ctrl.Antecedent(np.arange(0, 4.001, 0.01), "ce")
accion_ce = ctrl.Consequent(np.arange(-3, 3.001, 0.01), "accion_ce",
                            defuzzify_method="centroid")

ce["muy_baja"] = fuzz.trapmf(ce.universe, [0, 0, 0.9, 1.2])
ce["baja"]     = fuzz.trapmf(ce.universe, [0.9, 1.2, 1.5, 1.75])
ce["normal"]   = fuzz.trapmf(ce.universe, [1.5, 1.75, 1.95, 2.15])
ce["alta"]     = fuzz.trapmf(ce.universe, [1.95, 2.15, 2.7, 3.0])
ce["muy_alta"] = fuzz.trapmf(ce.universe, [2.7, 3.0, 4, 4])

accion_ce["mucha_nutriente"] = fuzz.trapmf(accion_ce.universe, [-3, -3, -2.75, -2.25])
accion_ce["nutriente"]       = fuzz.trimf(accion_ce.universe, [-3, -2, -1])
accion_ce["neutro"]          = fuzz.trimf(accion_ce.universe, [-0.5, 0, 0.5])
accion_ce["poca_agua"]       = fuzz.trimf(accion_ce.universe, [0.8, 1.8, 2.8])
accion_ce["agua"]            = fuzz.trapmf(accion_ce.universe, [2.25, 2.75, 3, 3])

reglas_ce = [
    ctrl.Rule(ce["muy_baja"], accion_ce["mucha_nutriente"]),
    ctrl.Rule(ce["baja"],     accion_ce["nutriente"]),
    ctrl.Rule(ce["normal"],   accion_ce["neutro"]),
    ctrl.Rule(ce["alta"],     accion_ce["poca_agua"]),
    ctrl.Rule(ce["muy_alta"], accion_ce["agua"]),
]
control_ce = ctrl.ControlSystemSimulation(ctrl.ControlSystem(reglas_ce))


def calcular(valor_ph, valor_ce):
    control_ph.input["ph"] = float(np.clip(valor_ph, 0, 14))
    control_ph.compute()
    a_ph = control_ph.output["accion_ph"]

    control_ce.input["ce"] = float(np.clip(valor_ce, 0, 4))
    control_ce.compute()
    a_ce = control_ce.output["accion_ce"]

    bomba_ph = "ninguna" if abs(a_ph) < 0.05 else ("ácido" if a_ph < 0 else "base")
    bomba_ce = "ninguna" if abs(a_ce) < 0.05 else ("nutriente" if a_ce < 0 else "agua")
    return {
        "accion_ph": a_ph, "bomba_ph": bomba_ph, "segundos_ph": abs(a_ph) * 10,
        "accion_ce": a_ce, "bomba_ce": bomba_ce, "segundos_ce": abs(a_ce) * 10,
    }


if __name__ == "__main__":
    print("Casos de prueba publicados por los autores (Tablas 8 y 13)\n")
    for valor_ph, valor_ce in [(6.0, 1.9), (5.3, 1.4), (7.0, 2.3)]:
        r = calcular(valor_ph, valor_ce)
        print(f"pH {valor_ph:>4} -> salida {r['accion_ph']:+.2f} | bomba {r['bomba_ph']:<8} {r['segundos_ph']:5.1f} s")
        print(f"CE {valor_ce:>4} -> salida {r['accion_ce']:+.2f} | bomba {r['bomba_ce']:<8} {r['segundos_ce']:5.1f} s\n")

    print("Ahora ingrese sus propios valores (escriba 'salir' para terminar).\n")
    while True:
        entrada_ph = input("pH (0 - 14): ").strip()
        if entrada_ph.lower() == "salir":
            break
        entrada_ce = input("CE en mS/cm (0 - 4): ").strip()
        if entrada_ce.lower() == "salir":
            break
        try:
            valor_ph = float(entrada_ph.replace(",", "."))
            valor_ce = float(entrada_ce.replace(",", "."))
        except ValueError:
            print("Valor no válido.\n")
            continue
        r = calcular(valor_ph, valor_ce)
        print(f"pH {valor_ph} -> {r['bomba_ph']} durante {r['segundos_ph']:.1f} s (salida {r['accion_ph']:+.2f})")
        print(f"CE {valor_ce} -> {r['bomba_ce']} durante {r['segundos_ce']:.1f} s (salida {r['accion_ce']:+.2f})\n")

    import matplotlib.pyplot as plt
    ph.view()
    ce.view()
    plt.show()
