#  Membuat Toko Buku dengan menggunakan Angular dan CodeIgniter dengan Form Login dan Fungsi CRUD

Kali ini kita akan akan membuat aplikasi Toko Buku dengan menggunakan Angular sebagai front-end dan CodeIgniter sebagai back-end yang dimana memuat fungsi CRUD ( Create, Read, Update, Delete ). 


**Berikut adalah Langkah-langkahnya :**

## 1. Membuat Project Angular
Langkah yang paling dasar dan awal untuk membuat aplikasi ini adalah membuat project angular dengan menggunakan perintah ```ng new toko_buku```

## 2. Membuat Component Login dan Buku
Pada aplikasi ini menggunakan komponen login dan Buku. Login merupakan halaman pertama ketika kita membuka project toko buku, dan setelah berhasil login maka akan diarahkan ke tampilan buku. Ketikkan perintah berikut ```ng g c login ``` dan ```ng g c buku```untuk membuat component login dan buku.

![1](https://user-images.githubusercontent.com/62317015/88682632-14b6c300-d11d-11ea-98de-193c42e4efd6.PNG)


Gambar diatas merupakan file yang terbentuk setelah kita membuat component login dan buku

## 3. Menambahkan Material Design
Kali ini kita akan membuat tampilan dari aplikasi, disini saya menggunakan material desain dari google. Untuk menggunakannya kita perlu menginstallnya dulu dengan perintah berikut  ```ng add @angular/material ```


Lalu kita membuat material design dengan cara membuat direktori dan file di dalam direktori yang bernama ```material/material.ts```. Berikut adalah isi kode dari  ```material.ts ``` : 
 ```ts
import { MatCheckboxModule } from '@angular/material/checkbox';
import { MatButtonModule } from '@angular/material/button';
import { MatInputModule } from '@angular/material/input';
import { MatAutocompleteModule } from '@angular/material/autocomplete';
import { MatDatepickerModule } from '@angular/material/datepicker';
import { MatFormFieldModule } from '@angular/material/form-field';
import { MatRadioModule } from '@angular/material/radio';
import { MatSelectModule } from '@angular/material/select';
import { MatSliderModule } from '@angular/material/slider';
import { MatSlideToggleModule } from '@angular/material/slide-toggle';
import { MatMenuModule } from '@angular/material/menu';
import { MatSidenavModule } from '@angular/material/sidenav';
import { MatToolbarModule } from '@angular/material/toolbar';
import { MatListModule } from '@angular/material/list';
import { MatGridListModule } from '@angular/material/grid-list';
import { MatCardModule } from '@angular/material/card';
import { MatStepperModule } from '@angular/material/stepper';
import { MatTabsModule } from '@angular/material/tabs';
import { MatExpansionModule } from '@angular/material/expansion';
import { MatButtonToggleModule } from '@angular/material/button-toggle';
import { MatChipsModule } from '@angular/material/chips';
import { MatIconModule } from '@angular/material/icon';
import { MatProgressSpinnerModule } from '@angular/material/progress-spinner';
import { MatProgressBarModule } from '@angular/material/progress-bar';
import { MatDialogModule } from '@angular/material/dialog';
import { MatTooltipModule } from '@angular/material/tooltip';
import { MatSnackBarModule } from '@angular/material/snack-bar';
import { MatTableModule } from '@angular/material/table';
import { MatSortModule } from '@angular/material/sort';
import { MatPaginatorModule } from '@angular/material/paginator';

export const MaterialDesign = [
   MatCheckboxModule,
   MatCheckboxModule,
   MatButtonModule,
   MatInputModule,
   MatAutocompleteModule,
   MatDatepickerModule,
   MatFormFieldModule,
   MatRadioModule,
   MatSelectModule,
   MatSliderModule,
   MatSlideToggleModule,
   MatMenuModule,
   MatSidenavModule,
   MatToolbarModule,
   MatListModule,
   MatGridListModule,
   MatCardModule,
   MatStepperModule,
   MatTabsModule,
   MatExpansionModule,
   MatButtonToggleModule,
   MatChipsModule,
   MatIconModule,
   MatProgressSpinnerModule,
   MatProgressBarModule,
   MatDialogModule,
   MatTooltipModule,
   MatSnackBarModule,
   MatTableModule,
   MatSortModule,
   MatPaginatorModule
]
 ```

Lalu untuk menggunakan nya kita harus melakukan konfigurasi pada  ``` app.module.ts ``` dan tambahkan kode module material design seperti berikut :  
 ```
...
...

// angular material design
import { MaterialDesign } from './material/material';

import { LoginComponent } from './login/login.component';
import { BukuComponent } from './buku/buku.component';

@NgModule({
  declarations: [
    AppComponent,
    LoginComponent,
    BukuComponent,
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    BrowserAnimationsModule,
    MaterialDesign,
  ],

..
..
```

## 4. Mengatur Routing Navigasi Halaman
Kita harus melakukan routing untuk mengatur navigasi halaman kita. Cara melakukan routing adalah dengan cara tambahkan kode berikut pada ```app-routing-module.ts``` : 
```php
mport { NgModule } from '@angular/core';
import { Routes, RouterModule } from '@angular/router';
import { LoginComponent } from './login/login.component'
import { BukuComponent } from './buku/buku.component'


const routes: Routes = [
  {
    path: 'login',
    component: LoginComponent
  },
  {
    path: '',
    redirectTo: 'login',
    pathMatch: 'full'
  },
  {
    path: 'buku',
    component: BukuComponent
  }
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
export class AppRoutingModule { }
```
Fungsi ```path``` disini adalah apabila isi dari path tersebut adalah kosong, maka halaman akan tertuju ke halaman login dan buku.
 
## 5. Membuat Desain UI Pada Halaman Utama (login)
Selanjutnyan kita akan membuat halaman UI pada halaman utama yaitu login, dan buku.
Langkah yang pertama adalah membuka file ``` app.component.html`` dan tambahkan kode berikut 
```html
<mat-toolbar>
  <span>{{title}}</span>
</mat-toolbar>

<router-outlet></router-outlet>
```
Pada kode diatas terdapat ```<router-outlet></router-outlet>``` yang berfungsi untuk menampilkan yang sudah dilakukan  routing pada langkah nya. 
Buatlah tampilan pada halaman login yang terletak pada direktori```login/login.component.html```. Berikut adalah kodenya : 
```
<div class="login-form-flex">
  <mat-card>
    <mat-form-field>
      <mat-label>Username</mat-label>
      <input matInput [(ngModel)]="data.username">
    </mat-form-field>
    <mat-form-field>
      <mat-label>Password</mat-label>
      <input type="password" matInput [(ngModel)]="data.password">
    </mat-form-field>
    <mat-card-actions>
      <div class="button-flex-container">
        <button mat-raised-button color="primary" (click)="masuk(data)">Login</button>
      </div>
    </mat-card-actions>
  </mat-card>
</div>
```

Kita juga bisa menambahkan css pada ``` login.component.html``` dengan menambahkan kode pada ```login.component.css``` seperti berikut : 
```
.login-form-flex {
  display: flex;
  justify-content: center;
  margin-top: 160px;
}

.button-flex-container {
  display: flex;
  width: 100%;
  justify-content: flex-end;
}

mat-card {
  width: 30%;
}

mat-form-field {
  width: 100%;
}
```
Agar bisa memproses input, maka kita harus menambahkan module form pada ```app.module.ts```
```ts
..
import { FormsModule } from '@angular/forms'
..
imports: [
    BrowserModule,
    AppRoutingModule,
    BrowserAnimationsModule,
    MaterialDesign,
    FormsModule
  ],
```
Setelah itu kita akan menambahkan suatu parameter data dan fungsi untuk login agar bisa berpindah halaman ke buku. Kita menggunakan logika if apabila kita memasukkan usename dan password benar maka kita akan redirect ke halaman buku. Berikut adalah kodenya :
```ts
import { Component, OnInit } from '@angular/core';
import { Router } from '@angular/router';

@Component({
  selector: 'app-login',
  templateUrl: './login.component.html',
  styleUrls: ['./login.component.css']
})
export class LoginComponent implements OnInit {

  constructor(
    public router: Router
  ) { }

  ngOnInit(): void {
  }
  data: any = {};
  masuk(data) {
    if ((data.username == 'admin') && (data.password == 'admin')) {
      this.router.navigate(['/buku']);
    }
  }
}
```

Berikut adalah tampilan dari login : 
![2](https://user-images.githubusercontent.com/62317015/88687041-f69f9180-d121-11ea-8139-298f511709db.PNG)

Setelah itu kita membuat UI dari halaman buku. Tambahkan kode pada file ```buku.component.html``` seperti berikut :
```html
<div class="container">
  <button class="btn-tambah" mat-raised-button color="primary" (click)="tambahBuku()">Tambah Pesanan</button>
  <mat-card>
      <mat-card-content>
          <mat-list>
              <mat-list-item >
                  <img matListAvatar src="assets/book2.png" alt="...">
                  <h3 matLine>Matematika Cerdas 1A</h3>
                  <p matLine>
                    <span>Karya Cipta Media</span>           
                  </p>  
                  <p matLine>
                    <span>Rp. 20000</span>           
                  </p>                
                 
                  <button mat-icon-button [matMenuTriggerFor]="menu" aria-label="Example icon-button with a menu">
                    <mat-icon>more_vert</mat-icon>
                  </button>
                  <mat-menu #menu="matMenu">
                    <button mat-menu-item>
                      <mat-icon>details</mat-icon>
                      <span>Detail</span>
                    </button>
                    <button mat-menu-item>
                      <mat-icon>edit</mat-icon>
                      <span>Edit</span>
                    </button>
                    <button mat-menu-item>
                      <mat-icon>delete</mat-icon>
                      <span>Delete</span>
                    </button>
                  </mat-menu>
              </mat-list-item>
          </mat-list>
      </mat-card-content>
  </mat-card>
</div> 
```
Berikut adalah tampilan dari halaman buku : 
![3](https://user-images.githubusercontent.com/62317015/88689015-310a2e00-d124-11ea-8509-3fcdc71ee578.PNG)

## NOTE : 
Untuk back-end saya masih mengalami masalah, sehingga data tidak dapat memanggil data yang ada pada database

![4](https://user-images.githubusercontent.com/62317015/88691233-cd353480-d126-11ea-8788-d7b0224e88dd.PNG)
