NOTA: A pesar de considerar las instancias de guardado y cargado de los datos, solo operan de buena manera, al momento de cambiar de una vista, landscape a portrait, y viceversa. Pero para el caso de regresar a la Mainactivity, (de la actividad sub-siguiente), el registro se elimina, no pude encontrar la causa al problema, o que me faltaría incorporar al código.

PARTE 1 MAIN ACTIVITY.JAVA

package com.creativereaction.formulario_contacto;

import android.app.DatePickerDialog;
import android.content.Intent;
import android.icu.util.Calendar;
import android.net.Uri;
import android.os.Build;
import android.support.annotation.RequiresApi;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.DatePicker;
import android.widget.EditText;
import android.widget.TextView;

import com.google.android.gms.appindexing.Action;
import com.google.android.gms.appindexing.AppIndex;
import com.google.android.gms.appindexing.Thing;
import com.google.android.gms.common.api.GoogleApiClient;

public class MainActivity extends AppCompatActivity implements View.OnClickListener {

    //variables Nombres
    String nc;
    EditText nombrecompleto;
    //variables Fecha
    String da;
    Button activador_fecha;
    EditText date;
    private int day, month, year;
    //Variables Teléfono
    String ph;
    EditText phone;
    //Variables Correo
    String em;
    EditText email;
    //Variables Descripción
    String des;
    EditText description;

    //Botón siguiente
    Button siguiente;

    //-----------------------------------------------------------------------


    /**
     * ATTENTION: This was auto-generated to implement the App Indexing API.
     * See https://g.co/AppIndexing/AndroidStudio for more information.
     */
    private GoogleApiClient client;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        


        nombrecompleto = (EditText) findViewById(R.id.fullname);

        activador_fecha = (Button) findViewById(R.id.activador_fecha);
        date = (EditText) findViewById(R.id.date);
        activador_fecha.setOnClickListener(this);

        phone = (EditText) findViewById(R.id.phone);

        email = (EditText) findViewById(R.id.email);

        description = (EditText) findViewById(R.id.description);

        siguiente = (Button) findViewById(R.id.siguiente);
        siguiente.setOnClickListener(this);

        //--------------------------------------------------------------------------



        // ATTENTION: This was auto-generated to implement the App Indexing API.
        // See https://g.co/AppIndexing/AndroidStudio for more information.
        client = new GoogleApiClient.Builder(this).addApi(AppIndex.API).build();
    }



    @RequiresApi(api = Build.VERSION_CODES.N)
    @Override
    public void onClick(View v) {
        if (v == activador_fecha) {
            final Calendar c = Calendar.getInstance();
            day=c.get(Calendar.DAY_OF_MONTH);
            month=c.get(Calendar.MONTH);
            year=c.get(Calendar.YEAR);

            DatePickerDialog datePickerDialog = new DatePickerDialog(this, new DatePickerDialog.OnDateSetListener() {
                @Override
                public void onDateSet(DatePicker View, int year, int monthOfYear, int dayOfMonth) {
                date.setText(dayOfMonth+"/"+(monthOfYear+1)+"/"+year);

                }
            }
                    ,day,month,year);
                    datePickerDialog.show();

        }
        if (v == siguiente){
            nc = nombrecompleto.getText().toString();
            da = date.getText().toString();
            ph = phone.getText().toString();
            em = email.getText().toString();
            des = description.getText().toString();

            Intent intent = new Intent(MainActivity.this, ConfirmarDatos.class);
            intent.putExtra(getResources().getString(R.string.pnombre_completo),nc);
            intent.putExtra(getResources().getString(R.string.pdate),da);
            intent.putExtra(getResources().getString(R.string.pphone),ph);
            intent.putExtra(getResources().getString(R.string.pemail),em);
            intent.putExtra(getResources().getString(R.string.pdescription),des);
            startActivity(intent);

        }


    }

    /**
     * ATTENTION: This was auto-generated to implement the App Indexing API.
     * See https://g.co/AppIndexing/AndroidStudio for more information.
     */
    public Action getIndexApiAction() {
        Thing object = new Thing.Builder()
                .setName("Main Page") // TODO: Define a title for the content shown.
                // TODO: Make sure this auto-generated URL is correct.
                .setUrl(Uri.parse("http://[ENTER-YOUR-URL-HERE]"))
                .build();
        return new Action.Builder(Action.TYPE_VIEW)
                .setObject(object)
                .setActionStatus(Action.STATUS_TYPE_COMPLETED)
                .build();
    }

    @Override
    public void onStart() {
        super.onStart();

        // ATTENTION: This was auto-generated to implement the App Indexing API.
        // See https://g.co/AppIndexing/AndroidStudio for more information.
        client.connect();
        AppIndex.AppIndexApi.start(client, getIndexApiAction());
    }

    @Override
    protected void onSaveInstanceState(Bundle guardaEstado) {
        super.onSaveInstanceState(guardaEstado);
        //guardamos en la variable nc, el texto del campo EditText
        nc = nombrecompleto.getText().toString();
        //lo guardamos en el Bundle
        guardaEstado.putString("text1", nc);
        //guardado telefono
        ph = phone.getText().toString();
        guardaEstado.putString("text2", ph);
        //guardado correo
        em = email.getText().toString();
        guardaEstado.putString("text3", em);
        //guardado descripción
        des = description.getText().toString();
        guardaEstado.putString("text4", des);
        //guardado fecha
        da = date.getText().toString();
        guardaEstado.putString("text5", da);
    }

    @Override
    protected void onRestoreInstanceState(Bundle recuperaEstado) {
        super.onRestoreInstanceState(recuperaEstado);
        //recuperamos el String del Bundle
        nc = recuperaEstado.getString("text1");
        //Seteamos el valor del EditText con el valor de nuestra cadena
        nombrecompleto.setText(nc);
        //cargado telefono
        ph = recuperaEstado.getString("text2");
        phone.setText(ph);
        //cargado correo
        em = recuperaEstado.getString("text3");
        email.setText(em);
        //cargado descripcion
        des = recuperaEstado.getString("text4");
        description.setText(des);
        //cargado fecha
        da = recuperaEstado.getString("text5");
    }


    @Override
    public void onStop() {
        super.onStop();

        // ATTENTION: This was auto-generated to implement the App Indexing API.
        // See https://g.co/AppIndexing/AndroidStudio for more information.
        AppIndex.AppIndexApi.end(client, getIndexApiAction());
        client.disconnect();
    }
}


PARTE 1.2 XML DEL ACTIVITY MAIN

<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/activity_main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    android:orientation="vertical"
    tools:context="com.creativereaction.formulario_contacto.MainActivity">



    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:layout_marginTop="@dimen/margen"
        >

        <ImageView
            android:id="@+id/imgvnombre_usuario"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:src="@drawable/nombre_usuario"
            />

        <TextView
            android:id="@+id/tvnombre_usuario"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Nombre Completo:"
            android:layout_gravity="center_vertical"
            android:textSize="@dimen/tamaño_letras"
            />

        <EditText
            android:id="@+id/fullname"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginLeft="@dimen/margen2"
            />
    </LinearLayout>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:layout_marginTop="@dimen/margen"
        >
        <ImageView
            android:id="@+id/imgvcalendario"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:src="@drawable/calendario"
            />

        <Button
            android:id="@+id/activador_fecha"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Fecha de nacimiento:"
            android:textSize="10dp"
            />

        <EditText
            android:id="@+id/date"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginLeft="@dimen/margen2"
            />
    </LinearLayout>

    <LinearLayout
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:layout_marginTop="@dimen/margen"
        >
        <ImageView
            android:id="@+id/imgvtelefono"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:src="@drawable/telefono"
            />
        <TextView
            android:id="@+id/tvtelefono"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center_vertical"
            android:text="Teléfono:"
            android:textSize="@dimen/tamaño_letras"
            />
        <EditText
            android:id="@+id/phone"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginLeft="@dimen/margen2"
            />
    </LinearLayout>

    <LinearLayout
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:layout_marginTop="@dimen/margen"
        >
        <ImageView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:src="@drawable/correo"
            />
        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center_vertical"
            android:text="Correo:"
            android:textSize="@dimen/tamaño_letras"
            />
        <EditText
            android:id="@+id/email"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginLeft="@dimen/margen2"
            />
    </LinearLayout>

    <LinearLayout
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:layout_marginTop="@dimen/margen"
        >
    <ImageView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:src="@drawable/descripcion"
        />
        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center_vertical"
            android:text="Descripción Contacto:"
            android:textSize="@dimen/tamaño_letras"
            />
        <EditText
            android:id="@+id/description"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginLeft="@dimen/margen2"
            />
    </LinearLayout>

    <Button
        android:id="@+id/siguiente"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="100dp"
        android:text="SIGUIENTE"
        android:textSize="20dp"
        />



</LinearLayout>



PARTE 2 ACTIVITY 2 - ConfirmarDatos.java

package com.creativereaction.formulario_contacto;

import android.content.Intent;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.TextView;

public class ConfirmarDatos extends AppCompatActivity implements View.OnClickListener {

    TextView CD_nombre_completo;
    TextView CD_fecha;
    TextView CD_telefono;
    TextView CD_correo;
    TextView CD_descripcion;
    Button b_editar_datos;

    String nc;
    String da;
    String ph;
    String em;
    String des;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_confirmar_datos);

        CD_nombre_completo = (TextView) findViewById(R.id.CD_nombre_completo);
        CD_fecha = (TextView) findViewById(R.id.CD_fecha);
        CD_telefono = (TextView) findViewById(R.id.CD_telefono);
        CD_correo = (TextView) findViewById(R.id.CD_correo);
        CD_descripcion = (TextView) findViewById(R.id.CD_descripcion);

        b_editar_datos = (Button) findViewById(R.id.b_editar_datos);
        b_editar_datos.setOnClickListener(this);

        String nombre_completo = getIntent().getExtras().getString(getResources().getString(R.string.pnombre_completo));
        String fecha = getIntent().getExtras().getString(getResources().getString(R.string.pdate));
        String telefono = getIntent().getExtras().getString(getResources().getString(R.string.pphone));
        String correo = getIntent().getExtras().getString(getResources().getString(R.string.pemail));
        String descripcion = getIntent().getExtras().getString(getResources().getString(R.string.pdescription));

        CD_nombre_completo.setText(nombre_completo);
        CD_fecha.setText(fecha);
        CD_telefono.setText(telefono);
        CD_correo.setText(correo);
        CD_descripcion.setText(descripcion);
    }

    @Override
    public void onClick(View view) {
        nc = CD_nombre_completo.getText().toString();
        da = CD_fecha.getText().toString();
        ph = CD_telefono.getText().toString();
        em = CD_correo.getText().toString();
        des = CD_descripcion.getText().toString();

        Intent intent = new Intent(ConfirmarDatos.this,MainActivity.class);
        intent.putExtra(getResources().getString(R.string.pnombre_completo),nc);
        intent.putExtra(getResources().getString(R.string.pdate),da);
        intent.putExtra(getResources().getString(R.string.pphone),ph);
        intent.putExtra(getResources().getString(R.string.pemail),em);
        intent.putExtra(getResources().getString(R.string.pdescription),des);
        startActivity(intent);
    }
}


Parte 2.1 XML Activity_confirmar_datos

<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/activity_confirmar_datos"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    tools:context="com.creativereaction.formulario_contacto.ConfirmarDatos"
    android:orientation="vertical"
    >

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Confirmar Datos"
        android:textSize="25dp"
        />
    <TextView
        android:id="@+id/CD_nombre_completo"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="@dimen/margen"
        android:textSize="15dp"

        />
    <TextView
        android:id="@+id/CD_fecha"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="@dimen/margen"
        android:textSize="15dp"
        />
    <TextView
        android:id="@+id/CD_telefono"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="@dimen/margen"
        android:textSize="15dp"
        />
    <TextView
        android:id="@+id/CD_correo"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="@dimen/margen"
        android:textSize="15dp"
        />
    <TextView
        android:id="@+id/CD_descripcion"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="@dimen/margen"
        android:textSize="15dp"
        />
    <Button
        android:id="@+id/b_editar_datos"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_marginTop="200dp"
        android:text="Editar Datos"
        android:textSize="20dp"
        />

</LinearLayout>


EXTRAS ARCHIVO STRINGS.XML

 <string name="app_name">Formulario de Contacto</string>
    <string name="pnombre_completo">nombre_completo</string>
    <string name="pdate">date</string>
    <string name="pphone">phone</string>
    <string name="pemail">email</string>
    <string name="pdescription">description</string>


EXTRAS ARCHIVO DIMENS.XML

<resources>
    <!-- Default screen margins, per the Android Design guidelines. -->
    <dimen name="activity_horizontal_margin">16dp</dimen>
    <dimen name="activity_vertical_margin">16dp</dimen>
    <dimen name="margen">20dp</dimen>
    <dimen name="tamaño_letras">15dp</dimen>
    <dimen name="margen2">5dp</dimen>
</resources>


