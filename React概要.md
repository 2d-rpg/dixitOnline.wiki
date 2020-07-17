# コンポーネントの作り方

まず，index.htmlの`body`内に以下のようにidが`root`に設定された`div`タグが存在する．
```html
<div id="root"></div>
```

この`div`タグをindex.jsで以下のようにrenderする．
```javascript
ReactDOM.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
  document.getElementById('root')
);
```
`ReactDOM#render`メソッドの第一引数が載せたいコンポーネント，第二引数がindex.html内の要素となる．

コンポーネントの作り方は，以下の2種類存在する．

## 1. 関数コンポーネント

```javascript
function Example() {
  // Declare a new state variable, which we'll call "count"
  const [count, setCount] = useState(0);
  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```

## 2. クラスコンポーネント

```javascript
class Example extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      count: 0
    };
  }

  render() {
    return (
      <div>
        <p>You clicked {this.state.count} times</p>
        <button onClick={() => this.setState({ count: this.state.count + 1 })}>
          Click me
        </button>
      </div>
    );
  }
}
```

# 参考文献

- [I'm getting error using laravel and react “Invalid DOM property `for`. Did you mean `htmlFor`”](https://stackoverflow.com/questions/59924585/im-getting-error-using-laravel-and-react-invalid-dom-property-for-did-you-m)