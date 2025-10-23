# main.py
import math
from mymodule import calc_y  # імпортуємо функцію з окремого модуля

# --- Функція 1 ---
def calc_z(alpha):
    """Обчислення виразу z = cos(α) + cos(2α) + cos(6α) + cos(7α)"""
    z = math.cos(alpha) + math.cos(2 * alpha) + math.cos(6 * alpha) + math.cos(7 * alpha)
    return z


# --- Основна частина ---
def main():
    # Введення даних
    alpha = float(input("Введіть значення α (у радіанах): "))
    n = int(input("Введіть натуральне число n: "))

    # Використання функцій
    z_result = calc_z(alpha)
    y_result = calc_y(n)  # функція з імпортованого модуля

    # Виведення результатів
    print(f"\nРезультат обчислення z = cos(α)+cos(2α)+cos(6α)+cos(7α): {z_result:.4f}")
    print(f"Результат обчислення y = 1*3*5*...(2n-1): {y_result}")


# Запуск програми
if __name__ == "__main__":
    main()
