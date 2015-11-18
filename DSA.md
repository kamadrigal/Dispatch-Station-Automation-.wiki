# Uso de la estructura datatable en C# para el manejo de datos.
<dd>La datatable es una estructura integrada en el lenguaje de programación C#. Dicha estructura es una tabla dinámica, que nos permite agrupar datos en una gran cantidad de maneras diferentes para  poder obtener la información que necesitamos. 
Las ventajas de utilizar tablas dinámicas son: se puede trabajar en distintas  dimensiones, es fácil filtrar la información, optimiza los recursos, aplicar funciones y procedimientos sobre ella es de fácil manipulación.  
Para usar dicha estructura en C# debe crearse una instancia con el tipo de información y etiqueta que usara. Una vez realizado dicho paso, usted como programador definirá cual será el algoritmo a seguir para manipular los datos.
</dd>
## Procedimiento
<dd>Por ejemplo, en el proyecto ‘Dispatch Station Automation’ realizado en Intel, utiliza la estructura datatable para manipular la información. Ya que lo que recibirá como parámetros será una tabla de Excel con una cantidad grande datos.
</dd>
```javascript
using System;
using System.Data;

class Program
{
    static void Main()
    {
	// Get the DataTable.
	DataTable table = GetTable();
	// ... Use the DataTable here with SQL.
    }

    /// <summary>
    /// This example method generates a DataTable.
    /// </summary>
    static DataTable GetTable()
    {
	// Here we create a DataTable with four columns.
	DataTable table = new DataTable();
	table.Columns.Add("ID", typeof(string));
	table.Columns.Add("DispatchStation", typeof(string));
	table.Columns.Add("Enabled", typeof(bool));
	table.Columns.Add("Ignored", typeof(bool));
	table.Columns.Add("ColorScheme", typeof(string));
	table.Columns.Add("SequencePolicy", typeof(string));
	table.Columns.Add("Rule", typeof(string));
	table.Columns.Add("DLISRule", typeof(string));
	table.Columns.Add("Entity", typeof(string));
	table.Columns.Add("FilterCriteria", typeof(string));
	table.Columns.Add("Operations", typeof(string));
	count = 0;
	
	return table;
    }
}
```
<dd>Primeramente, se define cual será la estructura de la tabla, para poder instanciarla como se observa en el codigo anterior, es importante agregar una variable contador para agregar un ‘ID’ por cada fila, y la búsqueda sea más fácil. Luego, se define el algoritmo para poder procesar dicha información de la mejor manera, en el cual consiste en pasar una tabla de Excel a datatable, pero antes debe ser filtrada, usando la distintas funcionalidades que proporciona la estructura datatable en C#, como se observa en el siguiente codigo. Una vez procesada la información se generara la tabla esperada.
</dd>
```javascript
protected void addRow_Click(object sender, EventArgs e)
{
        count += 1;
        DataRow dtrow = table.NewRow();
        dtrow["ID"] = count;
        dtrow["DispatchStation"] = newDS.Text;
		dtrow["Enabled"] = newEn;
		dtrow["Ignored",] = newIg;
		dtrow["ColorScheme"] = newCS.Text;
		dtrow["SequencePolicy"] = newSP.Text;
		dtrow["Rule"] = newRule.Text;
		dtrow["DLISRule"] = newDRule.Text;
		dtrow["Entity"] = newEnt.Text;
		dtrow["FilterCriteria"] = newFC.Text;
		dtrow["Operations"] = newOp.Text;
        table.Rows.Add(dtrow);
        table.DataBind();
}

if (Cache["createDS"] == null)
{
   // Fill the DataSet.                
   DataSet dataSet = FillDataSet();

   DataTable DispatchSation = dataSet.Tables["SalesOrderHeader"];

   EnumerableRowCollection<DataRow> query =
                        from order in orders.AsEnumerable()
                        where order.Field<bool>("OnlineOrderFlag") == true
                        orderby order.Field<decimal>("TotalDue")
                        select order;

   DataView view = query.AsDataView();
   Cache.Insert("ordersView", view);
}

DataView ordersView = (DataView)Cache["ordersView"];

GridView1.DataSource = ordersView;
GridView1.DataBind();

//Excel to Datatable
public DataTable ImportExceltoDatatable(string filepath)
{
    // string sqlquery= "Select * From [SheetName$] Where YourCondition";
    string sqlquery = "Select * From [DispatchStation$]";
    DataSet ds = new DataSet();
    string constring = @"Provider=Microsoft.ACE.OLEDB.12.0;Data Source=" + filepath + ";Extended Properties=\"Excel 12.0;HDR=YES;\"";
    OleDbConnection con = new OleDbConnection(constring + "");
    OleDbDataAdapter da = new OleDbDataAdapter(sqlquery, con);
    da.Fill(ds);
    DataTable dt = ds.Tables[0];
    return dt;
}
//Filtering
string operation = "";
string filterExp = "DispatchSation = "+name;
string sortExp = "Operation";
DataRow[] drarray;
drarray = InfDS.Select(filterExp, sortExp, DataViewRowState.CurrentRows);
for (int i=0; i < drarray.Length; i++)
{
   operation = operation + drarray;
}
```
## Conclusión 
<dd>Mediante este experimento nos dimos cuenta que el rendimiento es mucho mejor que el uso de listas, ya que proporciona, más rapidez a la hora de generar resultados y es más fácil manipular la información por las funciones proporcionadas por C#.
</dd>
## Bibliografía 
<dd>Microsoft (s. f.). DataTable (Clase) Recuperado de https://msdn.microsoft.com/es-es/library/system.data.datatable(v=vs.110).aspx

Pérez, B. (2015). Tupera (Versión Alnitak) [Software]. San José, Costa Rica.

Stack Exchanged (s. f.). How to create a DataTable in C# and how to add rows? Recuperado de http://stackoverflow.com/questions/1042618/how-to-create-a-datatable-in-c-sharp-and-how-to-add-rows

Stack Overflow (s. f.). Importing Excel into a DataTable Quickly Recuperado de http://stackoverflow.com/questions/17577184/importing-excel-into-a-datatable-quickly
</dd>