# Shadowfox
contact management system
package Calculater;

import java.util.Scanner;

public class CalculaterC {
	
	public static double add(double a,double b) {
		return a+b;
	}
	public static double subtract(double a,double b) {
		return a-b;
	}
	public static double multiply(double a,double b) {
		return a*b;
	}
	public static double divide(double a,double b) {
		if(b==0) {
			System.out.println("Error: Cannot divide");
			return 0;
		}
		return a/b;
	}
	public static double squareRoot(double a) {
		if(a<0) {
			System.out.println("Error: Negative number");
			return 0;
		}
		return Math.sqrt(a);
	}
	public static double power(double base,double exponent) {
		return Math.pow(base, exponent);
	}
	public static double celciusToFahrenheit(double c) {
		return (c*(9.0/5))+32;
	}
	public static double fahrenheitToCelcius(double f) {
		return (5.0/9)*(f-32);
	}
	public static double inrToUsd(double inr) {
		return inr*0.012;
	}
	public static double usdToInr(double usd) {
		return usd*83;
	}

	public static void main(String[] args) {
		Scanner sc = new Scanner(System.in);
		int choice;
		double a,b;

		do {
			System.out.println("\n--- Calculator ---");
			System.out.print("1]Addition\t");
			System.out.print("2]Subtraction\t ");
			System.out.print("3]Multiplication\t");
			System.out.print("4]Division\t");
			System.out.print("5]Square Root\t");
			System.out.print("6]Power\t");
			System.out.print("7]Temperature Converter\t");
			System.out.print("8]Currency Converter\t");
			System.out.print("9]Exit\n");

			System.out.print("Enter choice: ");
			choice = sc.nextInt();

			switch(choice) {

			case 1:
				System.out.print("Enter two numbers: ");
				a = sc.nextDouble();
				b = sc.nextDouble();
				System.out.println("Result: " + add(a,b));
				break;

			case 2:
				System.out.print("Enter two numbers: ");
				a = sc.nextDouble();
				b = sc.nextDouble();	
				System.out.println("Result: " + subtract(a,b));
				break;

			case 3:
				System.out.print("Enter two numbers: ");
				a = sc.nextDouble();
				b = sc.nextDouble();
				System.out.println("Result: " + multiply(a,b));
				break;

			case 4:
				System.out.print("Enter two numbers: ");
				a = sc.nextDouble();
				b = sc.nextDouble();
				System.out.println("Result: " + divide(a,b));
				break;

			case 5:
				System.out.print("Enter number: ");
				a = sc.nextDouble();
				System.out.println("Result: " + squareRoot(a));
				break;

			case 6:
				System.out.print("Enter base: ");
				double base = sc.nextDouble();
				System.out.print("Enter exponent: ");
				double exponent = sc.nextDouble();
				System.out.println("Result: " + power(base,exponent));
				break;

			case 7:
				System.out.print("1. Celsius to Fahrenheit");
				System.out.print("2. Fahrenheit to Celsius");
				int tempChoice = sc.nextInt();

				if(tempChoice == 1) {
					System.out.print("Enter Celsius: ");
					double c = sc.nextDouble();
					System.out.println("Result: " + celciusToFahrenheit(c));
				} else {
					System.out.print("Enter Fahrenheit: ");
					double f = sc.nextDouble();
					System.out.println("Result: " + fahrenheitToCelcius(f));
				}
				break;

			case 8:
				System.out.println("1. INR to USD");
				System.out.println("2. USD to INR");
				int curChoice = sc.nextInt();

				if(curChoice == 1) {
					System.out.print("Enter INR: ");
					double INR = sc.nextDouble();
					System.out.println("Result: " + inrToUsd(INR));
				} else {
					System.out.print("Enter USD: ");
					double usd = sc.nextDouble();
					System.out.println("Result: " + usdToInr(usd));
				}
				break;

			case 9:
				System.out.print("Exiting...");
				break;

			default:
			
			
				System.out.print("Invalid choice");
			}

		} while(choice != 9);   

		sc.close();
	}
