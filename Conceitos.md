# Métodos de Array

filter: Cria um novo array com todos os elementos que passam no teste implementado pela função fornecida.
(o parâmetro do filtro DEVE ser um retorno boolean)
let filteredArray = array.filter(element => element > 10);

map: Cria um novo array com os resultados da chamada de uma função para cada elemento do array.
não esquecer de atribuir o resultado a uam variavel, porque o map GERA um novo array.
let mappedArray = array.map(element => element * 2);

forEach: Executa uma função para cada elemento do array.
esse cara fornece para sua arrow function o elemento atual, o índice e o array completo, se necessário. (element, index, array)
array.forEach(element => console.log(element));

sort: Ordena os elementos do array e retorna o array.
recebe a função no seu parametro, que define a lógica de ordenação.
Se a - b for negativo, a vem antes de b.
Se a - b for positivo, b vem antes de a.
Se a - b for zero, a ordem não muda.
let sortedArray = array.sort((a, b) => a - b);


Manipulação do DOM
document.querySelector: Retorna o primeiro elemento dentro do documento que corresponde ao seletor especificado
document.createElement: Cria um novo elemento HTML especificado pelo seu tagName.
   let newElement = document.createElement('div');
element.addEventListener: Anexa um manipulador de eventos a um elemento.
 element.addEventListener('click', function() {
    console.log('Element clicked');
});

AJAX
var xhr = new XMLHttpRequest();
xhr.open("GET", "https://example.com/api");
xhr.send();
xhr.onreadystatechange = function() {
    if (xhr.readyState === 4 && xhr.status === 200) {
        var data = JSON.parse(xhr.responseText);
        console.log(data);
    }
};
