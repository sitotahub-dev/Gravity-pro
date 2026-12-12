
import tkinter as tk
from tkinter import messagebox

# Gravitational constant (SI units)
G = 6.67430e-11


def animate_gravity():
    try:
        # Get user inputs
        m1 = float(mass1_entry.get())
        m2 = float(mass2_entry.get())
        r = float(distance_entry.get())

        # Validate inputs
        if m1 <= 0 or m2 <= 0 or r <= 0:
            messagebox.showerror(
                "Input Error",
                "Please enter positive values!"
            )
            return

        # Calculate gravitational force
        force = G * m1 * m2 / (r ** 2)

        result_label.config(
            text=f"Gravity Force: {force:.6e} N"
        )

        # Clear previous drawing
        canvas.delete("all")

        # Draw title
        canvas.create_text(
            250, 30,
            text="GRAVITATIONAL ATTRACTION",
            fill="#f1c40f",
            font=("Consolas", 13, "bold")
        )

        # Draw first object
        canvas.create_oval(
            100, 100, 180, 180,
            fill="#3498db",
            outline="white",
            width=2
        )

        # Draw second object
        canvas.create_oval(
            320, 100, 400, 180,
            fill="#e74c3c",
            outline="white",
            width=2
        )

        # Object labels
        canvas.create_text(
            140, 195,
            text="OBJECT 1",
            fill="white",
            font=("Consolas", 10)
        )

        canvas.create_text(
            360, 195,
            text="OBJECT 2",
            fill="white",
            font=("Consolas", 10)
        )

        # Attraction arrows
        canvas.create_line(
            190, 135, 290, 135,
            fill="#f1c40f",
            width=3,
            arrow=tk.LAST
        )

        canvas.create_line(
            310, 155, 210, 155,
            fill="#f1c40f",
            width=3,
            arrow=tk.LAST
        )

        # Display calculated force
        canvas.create_text(
            250, 230,
            text=f"Force = {force:.6e} N",
            fill="#2ecc71",
            font=("Consolas", 11, "bold")
        )

    except ValueError:
        messagebox.showerror(
            "Input Error",
            "Please enter valid numbers!"
        )


def reset():
    mass1_entry.delete(0, tk.END)
    mass2_entry.delete(0, tk.END)
    distance_entry.delete(0, tk.END)

    result_label.config(
        text="Gravity Force: 0 N"
    )

    canvas.delete("all")


# Main window
root = tk.Tk()
root.title("GRAVITY SIMULATION")
root.geometry("600x650")
root.configure(bg="#202b27")
root.resizable(False, False)


# Main heading
title_label = tk.Label(
    root,
    text="GRAVITY SIMULATION",
    font=("Consolas", 20, "bold"),
    bg="#202b27",
    fg="#f1c40f"
)
title_label.pack(pady=15)


# Input frame
input_frame = tk.Frame(
    root,
    bg="#202b27"
)
input_frame.pack(pady=10)


# Mass 1
tk.Label(
    input_frame,
    text="Mass of Object 1 (kg):",
    bg="#202b27",
    fg="white",
    font=("Arial", 11)
).grid(row=0, column=0, padx=10, pady=8)

mass1_entry = tk.Entry(
    input_frame,
    font=("Arial", 12),
    width=15
)
mass1_entry.grid(row=0, column=1)


# Mass 2
tk.Label(
    input_frame,
    text="Mass of Object 2 (kg):",
    bg="#202b27",
    fg="white",
    font=("Arial", 11)
).grid(row=1, column=0, padx=10, pady=8)

mass2_entry = tk.Entry(
    input_frame,
    font=("Arial", 12),
    width=15
)
mass2_entry.grid(row=1, column=1)


# Distance
tk.Label(
    input_frame,
    text="Distance (meters):",
    bg="#202b27",
    fg="white",
    font=("Arial", 11)
).grid(row=2, column=0, padx=10, pady=8)

distance_entry = tk.Entry(
    input_frame,
    font=("Arial", 12),
    width=15
)
distance_entry.grid(row=2, column=1)


# Buttons
button_frame = tk.Frame(
    root,
    bg="#202b27"
)
button_frame.pack(pady=15)

calculate_button = tk.Button(
    button_frame,
    text="CALCULATE & VISUALIZE",
    command=animate_gravity,
    bg="#2980b9",
    fg="white",
    font=("Arial", 11, "bold"),
    padx=12,
    pady=8
)
calculate_button.grid(row=0, column=0, padx=8)

reset_button = tk.Button(
    button_frame,
    text="RESET",
    command=reset,
    bg="#c0392b",
    fg="white",
    font=("Arial", 11, "bold"),
    padx=12,
    pady=8
)
reset_button.grid(row=0, column=1, padx=8)


# Result label
result_label = tk.Label(
    root,
    text="Gravity Force: 0 N",
    bg="#202b27",
    fg="#2ecc71",
    font=("Consolas", 14, "bold")
)
result_label.pack(pady=10)


# Animation canvas
canvas = tk.Canvas(
    root,
    width=500,
    height=270,
    bg="#17202a",
    highlightthickness=2,
    highlightbackground="#f1c40f"
)
canvas.pack(pady=15)


# Start application
root.mainloop()
