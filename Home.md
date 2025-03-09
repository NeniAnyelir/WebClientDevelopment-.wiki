Welcome to the WebClientDevelopment- wiki!
// 1. Menghitung luas persegi panjang
function areaOfRectangle(length: number, width: number): number {
    return length * width;
}
console.log(areaOfRectangle(5, 3)); // Output: 15

// 2. Menghitung diameter, keliling, dan luas lingkaran
function circleCalculations(radius: number) {
    const diameter = 2 * radius;
    const circumference = 2 * Math.PI * radius;
    const area = Math.PI * radius * radius;
    console.log(`Diameter: ${diameter}, Circumference: ${circumference.toFixed(4)}, Area: ${area.toFixed(4)}`);
}
circleCalculations(5);

// 3. Menentukan sudut ketiga dari segitiga jika dua sudut diketahui
function thirdAngle(a: number, b: number): number {
    return 180 - (a + b);
}
console.log(thirdAngle(80, 65)); // Output: 35

// 4. Menghitung selisih hari antara dua tanggal
function dateDifference(date1: string, date2: string): number {
    const d1 = new Date(date1);
    const d2 = new Date(date2);
    const difference = Math.abs(d2.getTime() - d1.getTime());
    return difference / (1000 * 60 * 60 * 24);
}
console.log(dateDifference("2024-03-19", "2024-03-21")); // Output: 2

// 5. Mengambil inisial nama dalam huruf besar
function getInitials(name: string): string {
    return name.split(' ').map(n => n[0].toUpperCase()).join('');
}
console.log(getInitials("John Doe")); // Output: JD